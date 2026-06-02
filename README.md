<?php
// =============================================================================
// ZLN INJERA FACTORY - COMPLETE WORKFLOW MANAGEMENT SYSTEM
// Version: 7.0 - Fully Functional with All Modules
// =============================================================================

session_start();
error_reporting(E_ALL);
ini_set('display_errors', 1);

// =============================================================================
// DATABASE CONFIGURATION
// =============================================================================
define('DB_HOST', 'localhost');
define('DB_USER', 'root');
define('DB_PASS', 'root');
define('DB_NAME', 'zln_injera_db');
define('DB_PORT', 8889);
define('BASE_URL', 'http://localhost:8888/zln_injera/');

$conn = new mysqli(DB_HOST, DB_USER, DB_PASS, DB_NAME, DB_PORT);
if ($conn->connect_error) die("Connection failed: " . $conn->connect_error);
$conn->set_charset('utf8mb4');

// =============================================================================
// DATABASE FUNCTIONS
// =============================================================================
function db_query($sql, $params = []) {
    global $conn;
    if (!empty($params)) {
        $stmt = $conn->prepare($sql);
        if (!$stmt) return false;
        $types = str_repeat('s', count($params));
        $stmt->bind_param($types, ...$params);
        $stmt->execute();
        $result = $stmt->get_result();
        $stmt->close();
        return $result;
    }
    return $conn->query($sql);
}

function db_get_row($sql, $params = []) {
    $res = db_query($sql, $params);
    return $res ? $res->fetch_assoc() : null;
}

function db_get_all($sql, $params = []) {
    $res = db_query($sql, $params);
    return $res ? $res->fetch_all(MYSQLI_ASSOC) : [];
}

function db_insert($sql, $params = []) {
    global $conn;
    $stmt = $conn->prepare($sql);
    if (!$stmt) return 0;
    $types = str_repeat('s', count($params));
    $stmt->bind_param($types, ...$params);
    $stmt->execute();
    $id = $stmt->insert_id;
    $stmt->close();
    return $id;
}

function db_update($sql, $params = []) {
    global $conn;
    $stmt = $conn->prepare($sql);
    if (!$stmt) return 0;
    $types = str_repeat('s', count($params));
    $stmt->bind_param($types, ...$params);
    $stmt->execute();
    $affected = $stmt->affected_rows;
    $stmt->close();
    return $affected;
}

function redirect($page, $message = '', $type = 'success') {
    if ($message) $_SESSION['flash'] = ['type' => $type, 'text' => $message];
    header('Location: ' . BASE_URL . '?page=' . $page);
    exit;
}

function display_flash() {
    if (isset($_SESSION['flash'])) {
        echo '<div class="alert alert-' . $_SESSION['flash']['type'] . '">' . htmlspecialchars($_SESSION['flash']['text']) . '</div>';
        unset($_SESSION['flash']);
    }
}

function csrf_token() {
    if (empty($_SESSION['csrf_token'])) $_SESSION['csrf_token'] = bin2hex(random_bytes(32));
    return $_SESSION['csrf_token'];
}

function verify_csrf($token) {
    return isset($_SESSION['csrf_token']) && hash_equals($_SESSION['csrf_token'], $token);
}

function log_activity($user_id, $action, $table_name = null, $record_id = null, $details = null) {
    $ip = $_SERVER['REMOTE_ADDR'] ?? '';
    db_insert("INSERT INTO activity_log (user_id, action, table_name, record_id, details, ip_address) VALUES (?, ?, ?, ?, ?, ?)",
        [$user_id, $action, $table_name, $record_id, $details, $ip]);
}

function isLoggedIn() { return isset($_SESSION['user']); }
function getUserRole() { return $_SESSION['user']['role'] ?? null; }

// =============================================================================
// INVENTORY UPDATE FUNCTIONS
// =============================================================================
function updateRawMaterialStock($material_name, $quantity, $operation = 'add') {
    if ($operation == 'add') {
        db_update("UPDATE raw_materials_inventory SET current_stock = current_stock + ? WHERE material_name = ?", [$quantity, $material_name]);
    } else {
        db_update("UPDATE raw_materials_inventory SET current_stock = current_stock - ? WHERE material_name = ?", [$quantity, $material_name]);
    }
}

function updateFlourInventory($flour_type, $quantity, $operation = 'add') {
    if ($operation == 'add') {
        db_update("UPDATE flour_inventory SET current_stock = current_stock + ? WHERE flour_type = ?", [$quantity, $flour_type]);
    } else {
        db_update("UPDATE flour_inventory SET current_stock = current_stock - ? WHERE flour_type = ?", [$quantity, $flour_type]);
    }
}

// =============================================================================
// ROUTING
// =============================================================================
$page = $_GET['page'] ?? 'login';
$action = $_POST['action'] ?? '';

// Logout
if ($page === 'logout') {
    session_destroy();
    redirect('login', 'Logged out successfully.', 'info');
}

// =============================================================================
// LOGIN HANDLER
// =============================================================================
if ($page === 'login' && $_SERVER['REQUEST_METHOD'] === 'POST' && isset($_POST['login'])) {
    $username = trim($_POST['username'] ?? '');
    $password = $_POST['password'] ?? '';
    $user = db_get_row("SELECT * FROM users WHERE username = ? AND is_active = 1", [$username]);
    if ($user && password_verify($password, $user['password'])) {
        $_SESSION['user'] = [
            'id' => $user['id'],
            'username' => $user['username'],
            'full_name' => $user['full_name'],
            'role' => $user['role'],
            'email' => $user['email']
        ];
        db_update("UPDATE users SET last_login = NOW() WHERE id = ?", [$user['id']]);
        log_activity($user['id'], 'login', 'users', $user['id']);
        
        $role_pages = [
            'company_head' => 'company_dashboard',
            'production_manager' => 'production_dashboard',
            'store_keeper' => 'store_dashboard',
            'grinding_manager' => 'grinding_dashboard',
            'flour_manager' => 'flour_dashboard',
            'baking_manager' => 'baking_dashboard',
            'packing_manager' => 'packing_dashboard'
        ];
        redirect($role_pages[$user['role']] ?? 'login', 'Login successful.');
    } else {
        $error = 'Invalid username or password';
    }
}

// =============================================================================
// STORE KEEPER ACTIONS
// =============================================================================
if ($action === 'receive_materials' && getUserRole() === 'store_keeper') {
    if (!verify_csrf($_POST['csrf_token'] ?? '')) die('CSRF validation failed');
    
    $receive_date = $_POST['receive_date'];
    $supplier_id = $_POST['supplier_id'];
    $material_name = $_POST['material_name'];
    $quantity = $_POST['quantity_received'];
    $unit = $_POST['unit'];
    $batch_number = $_POST['batch_number'] ?? null;
    $invoice_number = $_POST['invoice_number'] ?? null;
    $cost_per_unit = !empty($_POST['cost_per_unit']) ? $_POST['cost_per_unit'] : null;
    $notes = $_POST['notes'] ?? null;
    
    $receiving_id = db_insert("
        INSERT INTO raw_material_receiving 
        (receive_date, supplier_id, material_name, quantity_received, unit, batch_number, invoice_number, cost_per_unit, received_by, notes, status)
        VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, 'pending')
    ", [$receive_date, $supplier_id, $material_name, $quantity, $unit, $batch_number, $invoice_number, $cost_per_unit, $_SESSION['user']['id'], $notes]);
    
    if ($receiving_id) {
        log_activity($_SESSION['user']['id'], 'received_materials', 'raw_material_receiving', $receiving_id, "$quantity $unit of $material_name");
        redirect('store_dashboard', 'Materials received. Awaiting production manager approval.', 'success');
    } else {
        redirect('store_dashboard', 'Failed to record receiving.', 'danger');
    }
}

if ($action === 'transfer_to_grinding' && getUserRole() === 'store_keeper') {
    if (!verify_csrf($_POST['csrf_token'] ?? '')) die('CSRF validation failed');
    
    $transfer_date = $_POST['transfer_date'];
    $material_name = $_POST['material_name'];
    $quantity = $_POST['quantity_transferred'];
    $batch_reference = $_POST['batch_reference'] ?? null;
    
    $stock = db_get_row("SELECT current_stock FROM raw_materials_inventory WHERE material_name = ?", [$material_name]);
    if (!$stock || $stock['current_stock'] < $quantity) {
        redirect('store_dashboard', 'Insufficient stock available.', 'danger');
    }
    
    $transfer_id = db_insert("
        INSERT INTO material_transfer_to_grinding 
        (transfer_date, material_name, quantity_transferred, unit, issued_by, batch_reference, status, received_by)
        VALUES (?, ?, ?, 'kg', ?, ?, 'pending', 4)
    ", [$transfer_date, $material_name, $quantity, $_SESSION['user']['id'], $batch_reference]);
    
    if ($transfer_id) {
        db_update("UPDATE raw_materials_inventory SET current_stock = current_stock - ? WHERE material_name = ?", [$quantity, $material_name]);
        log_activity($_SESSION['user']['id'], 'transferred_to_grinding', 'material_transfer_to_grinding', $transfer_id, "$quantity kg of $material_name");
        redirect('store_dashboard', 'Material transferred to grinding mill.', 'success');
    } else {
        redirect('store_dashboard', 'Transfer failed.', 'danger');
    }
}

// =============================================================================
// PRODUCTION MANAGER - APPROVE RECEIVING
// =============================================================================
if ($action === 'approve_receiving' && getUserRole() === 'production_manager') {
    if (!verify_csrf($_POST['csrf_token'] ?? '')) die('CSRF validation failed');
    $receiving_id = $_POST['receiving_id'];
    $receiving = db_get_row("SELECT * FROM raw_material_receiving WHERE id = ?", [$receiving_id]);
    if ($receiving) {
        db_update("UPDATE raw_material_receiving SET status = 'approved', approved_by = ? WHERE id = ?", [$_SESSION['user']['id'], $receiving_id]);
        updateRawMaterialStock($receiving['material_name'], $receiving['quantity_received'], 'add');
        log_activity($_SESSION['user']['id'], 'approved_receiving', 'raw_material_receiving', $receiving_id, "Approved " . $receiving['quantity_received'] . " " . $receiving['material_name']);
        redirect('production_dashboard', 'Materials approved and added to inventory.', 'success');
    } else {
        redirect('production_dashboard', 'Receiving record not found.', 'danger');
    }
}

// =============================================================================
// GRINDING MANAGER - RECEIVE MATERIALS & PRODUCE FLOUR
// =============================================================================
if ($action === 'receive_for_grinding' && getUserRole() === 'grinding_manager') {
    if (!verify_csrf($_POST['csrf_token'] ?? '')) die('CSRF validation failed');
    $transfer_id = $_POST['transfer_id'];
    $received_quantity = $_POST['received_quantity'];
    db_update("UPDATE material_transfer_to_grinding SET status = 'received', received_quantity = ?, received_by = ? WHERE id = ?", 
        [$received_quantity, $_SESSION['user']['id'], $transfer_id]);
    log_activity($_SESSION['user']['id'], 'received_for_grinding', 'material_transfer_to_grinding', $transfer_id, "Received $received_quantity kg");
    redirect('grinding_dashboard', 'Materials received successfully.', 'success');
}

if ($action === 'record_grinding' && getUserRole() === 'grinding_manager') {
    if (!verify_csrf($_POST['csrf_token'] ?? '')) die('CSRF validation failed');
    $transfer_id = $_POST['transfer_id'];
    $teff_quantity = $_POST['teff_quantity'];
    $flour_produced = $_POST['flour_produced'];
    $waste = $_POST['waste'] ?? 0;
    
    $insert_id = db_insert("
        INSERT INTO grinding_production (production_date, transfer_id, teff_type, teff_quantity_used, flour_produced, waste_quantity, ground_by)
        VALUES (CURDATE(), ?, 'mixed', ?, ?, ?, ?)
    ", [$transfer_id, $teff_quantity, $flour_produced, $waste, $_SESSION['user']['id']]);
    
    if ($insert_id) {
        db_insert("
            INSERT INTO flour_transfer_to_classification (transfer_date, grinding_production_id, flour_quantity, flour_type, issued_by, received_by, status)
            VALUES (CURDATE(), ?, ?, 'Teff Flour', ?, 5, 'pending')
        ", [$insert_id, $flour_produced, $_SESSION['user']['id']]);
        log_activity($_SESSION['user']['id'], 'recorded_grinding', 'grinding_production', $insert_id, "Produced $flour_produced kg flour");
        redirect('grinding_dashboard', 'Grinding recorded. Flour sent to classification.', 'success');
    }
    redirect('grinding_dashboard', 'Failed to record grinding.', 'danger');
}

// =============================================================================
// FLOUR MANAGER - RECEIVE FLOUR & RELEASE TO BAKING
// =============================================================================
if ($action === 'receive_flour' && getUserRole() === 'flour_manager') {
    if (!verify_csrf($_POST['csrf_token'] ?? '')) die('CSRF validation failed');
    $transfer_id = $_POST['transfer_id'];
    $received_quantity = $_POST['received_quantity'];
    $quality_grade = $_POST['quality_grade'];
    
    db_update("UPDATE flour_transfer_to_classification SET status = 'received', received_quantity = ?, quality_grade = ?, received_by = ? WHERE id = ?", 
        [$received_quantity, $quality_grade, $_SESSION['user']['id'], $transfer_id]);
    
    updateFlourInventory($quality_grade == 'Grade_1' ? 'White Teff Flour' : 'Mixed Teff Flour', $received_quantity, 'add');
    log_activity($_SESSION['user']['id'], 'received_flour', 'flour_transfer_to_classification', $transfer_id, "Received $received_quantity kg");
    redirect('flour_dashboard', 'Flour received and added to inventory.', 'success');
}

if ($action === 'release_flour_to_baking' && getUserRole() === 'flour_manager') {
    if (!verify_csrf($_POST['csrf_token'] ?? '')) die('CSRF validation failed');
    $flour_type = $_POST['flour_type'];
    $quantity = $_POST['quantity'];
    
    $inventory = db_get_row("SELECT current_stock FROM flour_inventory WHERE flour_type = ?", [$flour_type]);
    if (!$inventory || $inventory['current_stock'] < $quantity) {
        redirect('flour_dashboard', 'Insufficient flour stock.', 'danger');
    }
    
    db_insert("
        INSERT INTO flour_release_to_baking (release_date, flour_type, quantity_released, unit, issued_by, received_by, status)
        VALUES (CURDATE(), ?, ?, 'kg', ?, 6, 'pending')
    ", [$flour_type, $quantity, $_SESSION['user']['id']]);
    
    updateFlourInventory($flour_type, $quantity, 'subtract');
    log_activity($_SESSION['user']['id'], 'released_flour_to_baking', 'flour_release_to_baking', 0, "Released $quantity kg of $flour_type");
    redirect('flour_dashboard', 'Flour released to baking department.', 'success');
}

// =============================================================================
// BAKING MANAGER - RECEIVE FLOUR & PRODUCE INJERA
// =============================================================================
if ($action === 'receive_flour_for_baking' && getUserRole() === 'baking_manager') {
    if (!verify_csrf($_POST['csrf_token'] ?? '')) die('CSRF validation failed');
    $release_id = $_POST['release_id'];
    $received_quantity = $_POST['received_quantity'];
    
    db_update("UPDATE flour_release_to_baking SET status = 'received', received_quantity = ?, received_by = ? WHERE id = ?", 
        [$received_quantity, $_SESSION['user']['id'], $release_id]);
    log_activity($_SESSION['user']['id'], 'received_flour_for_baking', 'flour_release_to_baking', $release_id, "Received $received_quantity kg flour");
    redirect('baking_dashboard', 'Flour received.', 'success');
}

if ($action === 'record_baking' && getUserRole() === 'baking_manager') {
    if (!verify_csrf($_POST['csrf_token'] ?? '')) die('CSRF validation failed');
    $release_id = $_POST['release_id'];
    $shift = $_POST['shift'];
    $flour_quantity = $_POST['flour_quantity'];
    $injera_produced = $_POST['injera_produced'];
    $consumed = $_POST['quantity_consumed'] ?? 0;
    $wasted = $_POST['quantity_wasted'] ?? 0;
    $quality = $_POST['quality_rating'] ?? 'Good';
    $workers = $_POST['workers'] ?? 0;
    
    $release = db_get_row("SELECT flour_type FROM flour_release_to_baking WHERE id = ?", [$release_id]);
    
    $production_id = db_insert("
        INSERT INTO baking_production (production_date, shift, flour_release_id, flour_type, flour_quantity_used, 
            injera_produced, quantity_consumed, quantity_wasted, workers_count, quality_rating, produced_by, supervisor_name)
        VALUES (CURDATE(), ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, 'Habtamu Kifle')
    ", [$shift, $release_id, $release['flour_type'], $flour_quantity, $injera_produced, $consumed, $wasted, $workers, $quality, $_SESSION['user']['id']]);
    
    if ($production_id) {
        $net = $injera_produced - $consumed - $wasted;
        db_insert("
            INSERT INTO injera_transfer_to_packing (transfer_date, baking_production_id, quantity_injera, weight_kg, issued_by, received_by, status)
            VALUES (CURDATE(), ?, ?, ?, 6, 7, 'pending')
        ", [$production_id, $net, $net * 0.250]);
        log_activity($_SESSION['user']['id'], 'recorded_baking', 'baking_production', $production_id, "Produced $injera_produced injera");
        redirect('baking_dashboard', 'Baking recorded. Injera sent to packing.', 'success');
    }
    redirect('baking_dashboard', 'Failed to record baking.', 'danger');
}

// =============================================================================
// PACKING MANAGER - RECEIVE INJERA & PACK
// =============================================================================
if ($action === 'receive_injera_for_packing' && getUserRole() === 'packing_manager') {
    if (!verify_csrf($_POST['csrf_token'] ?? '')) die('CSRF validation failed');
    $transfer_id = $_POST['transfer_id'];
    $received_quantity = $_POST['received_quantity'];
    
    db_update("UPDATE injera_transfer_to_packing SET status = 'received', received_quantity = ?, received_by = ? WHERE id = ?", 
        [$received_quantity, $_SESSION['user']['id'], $transfer_id]);
    log_activity($_SESSION['user']['id'], 'received_injera_for_packing', 'injera_transfer_to_packing', $transfer_id, "Received $received_quantity injera");
    redirect('packing_dashboard', 'Injera received.', 'success');
}

if ($action === 'record_packing' && getUserRole() === 'packing_manager') {
    if (!verify_csrf($_POST['csrf_token'] ?? '')) die('CSRF validation failed');
    $transfer_id = $_POST['transfer_id'];
    $cartons = $_POST['cartons'];
    $serial_start = $_POST['serial_start'] ?? null;
    
    $packing_id = db_insert("
        INSERT INTO packing_process (packing_date, transfer_id, number_of_cartons, carton_serial_start, carton_serial_end, packed_by, export_ready)
        VALUES (CURDATE(), ?, ?, ?, ?, ?, 1)
    ", [$transfer_id, $cartons, $serial_start, $serial_start ? $serial_start + $cartons - 1 : null, $_SESSION['user']['id']]);
    
    if ($packing_id) {
        log_activity($_SESSION['user']['id'], 'recorded_packing', 'packing_process', $packing_id, "Packed $cartons cartons");
        redirect('packing_dashboard', 'Packing completed. Ready for export.', 'success');
    }
    redirect('packing_dashboard', 'Failed to record packing.', 'danger');
}

// =============================================================================
// COMPANY HEAD - CREATE EXPORT
// =============================================================================
if ($action === 'create_export' && getUserRole() === 'company_head') {
    if (!verify_csrf($_POST['csrf_token'] ?? '')) die('CSRF validation failed');
    db_insert("
        INSERT INTO export_orders (order_date, customer_name, customer_country, quantity_cartons, shipping_date, status, created_by)
        VALUES (CURDATE(), ?, ?, ?, ?, 'pending', ?)
    ", [$_POST['customer_name'], $_POST['country'], $_POST['cartons'], $_POST['shipping_date'], $_SESSION['user']['id']]);
    log_activity($_SESSION['user']['id'], 'created_export_order', 'export_orders', 0, "Order for " . $_POST['customer_name']);
    redirect('export_orders', 'Export order created successfully.', 'success');
}

// =============================================================================
// STORE KEEPER DASHBOARD
// =============================================================================
if ($page === 'store_dashboard' && getUserRole() === 'store_keeper'):
    $pending_receiving = db_get_all("
        SELECT r.*, s.supplier_name 
        FROM raw_material_receiving r 
        JOIN suppliers s ON r.supplier_id = s.id 
        WHERE r.status = 'pending' 
        ORDER BY r.receive_date DESC
    ");
    $inventory = db_get_all("SELECT * FROM raw_materials_inventory ORDER BY material_name");
    $pending_transfers = db_get_all("SELECT * FROM material_transfer_to_grinding WHERE status = 'pending' ORDER BY transfer_date DESC");
    $suppliers = db_get_all("SELECT * FROM suppliers ORDER BY supplier_name");
    ?>
    <!DOCTYPE html>
    <html>
    <head>
        <title>Store Keeper - ZLN Injera</title>
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
        <style>
            * { margin: 0; padding: 0; box-sizing: border-box; }
            body { font-family: 'Segoe UI', sans-serif; background: #f0f2f5; }
            .sidebar { width: 280px; background: #1a1a2e; color: white; position: fixed; height: 100vh; padding: 20px; overflow-y: auto; }
            .main-content { margin-left: 280px; padding: 25px; }
            .header { background: white; padding: 20px; border-radius: 12px; margin-bottom: 20px; display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; }
            .header h1 { color: #2c3e50; font-size: 1.8rem; }
            .card { background: white; border-radius: 12px; margin-bottom: 20px; overflow: hidden; }
            .card-header { padding: 18px 25px; border-bottom: 2px solid #eee; font-weight: bold; background: white; }
            .card-body { padding: 20px; }
            .form-group { margin-bottom: 15px; }
            .form-group label { display: block; margin-bottom: 6px; font-weight: 500; font-size: 0.85rem; color: #2c3e50; }
            .form-control { width: 100%; padding: 10px; border: 2px solid #ddd; border-radius: 8px; }
            .form-control:focus { outline: none; border-color: #3498db; }
            .form-row { display: flex; gap: 15px; flex-wrap: wrap; }
            .form-row .form-group { flex: 1; min-width: 180px; }
            .btn { padding: 10px 20px; border: none; border-radius: 8px; cursor: pointer; font-weight: 600; transition: all 0.3s; }
            .btn-success { background: #27ae60; color: white; }
            .btn-primary { background: #3498db; color: white; }
            .btn-sm { padding: 5px 12px; font-size: 12px; }
            .table-responsive { overflow-x: auto; }
            table { width: 100%; border-collapse: collapse; }
            th, td { padding: 12px; text-align: left; border-bottom: 1px solid #eee; }
            th { background: #f8f9fa; font-weight: 600; }
            .badge { padding: 4px 12px; border-radius: 20px; font-size: 11px; font-weight: 600; }
            .badge-success { background: #d4edda; color: #155724; }
            .badge-warning { background: #fff3cd; color: #856404; }
            .badge-danger { background: #f8d7da; color: #721c24; }
            .stats-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 20px; margin-bottom: 30px; }
            .stat-card { background: white; padding: 20px; border-radius: 12px; text-align: center; box-shadow: 0 2px 10px rgba(0,0,0,0.05); }
            .stat-number { font-size: 2rem; font-weight: bold; color: #3498db; }
            .nav-item { display: block; padding: 12px 15px; color: white; text-decoration: none; border-radius: 8px; margin-bottom: 5px; }
            .nav-item:hover, .nav-item.active { background: #3498db; }
            .nav-icon { margin-right: 12px; }
            .alert { padding: 12px 15px; border-radius: 8px; margin-bottom: 20px; }
            .alert-success { background: #d4edda; color: #155724; border: 1px solid #c3e6cb; }
            .alert-danger { background: #f8d7da; color: #721c24; border: 1px solid #f5c6cb; }
            @media (max-width: 768px) { .sidebar { transform: translateX(-100%); position: fixed; z-index: 1000; transition: transform 0.3s; } .sidebar.active { transform: translateX(0); } .main-content { margin-left: 0; } .mobile-menu-toggle { display: block; position: fixed; top: 15px; left: 15px; z-index: 1001; background: #3498db; color: white; border: none; border-radius: 8px; padding: 10px 15px; cursor: pointer; } }
            .mobile-menu-toggle { display: none; }
        </style>
    </head>
    <body>
        <button class="mobile-menu-toggle" id="menuToggle">☰ Menu</button>
        <div class="sidebar" id="sidebar">
            <div style="text-align: center; padding: 20px 0;">
                <h2>🏪 Store Keeper</h2>
                <small>Raw Materials Store</small>
            </div>
            <nav>
                <a href="?page=store_dashboard" class="nav-item active"><span class="nav-icon">📊</span> Dashboard</a>
                <a href="#receive" class="nav-item"><span class="nav-icon">📥</span> Receive Materials</a>
                <a href="#transfer" class="nav-item"><span class="nav-icon">🔄</span> Transfer to Grinding</a>
                <a href="#inventory" class="nav-item"><span class="nav-icon">📦</span> Inventory</a>
                <a href="?page=logout" class="nav-item"><span class="nav-icon">🚪</span> Logout</a>
            </nav>
        </div>
        
        <div class="main-content">
            <div class="header">
                <h1>🏪 Store Keeper Dashboard</h1>
                <div>Welcome, <?php echo htmlspecialchars($_SESSION['user']['full_name']); ?></div>
            </div>
            
            <?php display_flash(); ?>
            
            <div class="stats-grid">
                <div class="stat-card"><div class="stat-number"><?php echo count($pending_receiving); ?></div><div>Pending Approval</div></div>
                <div class="stat-card"><div class="stat-number"><?php echo count($pending_transfers); ?></div><div>Pending Transfers</div></div>
                <div class="stat-card"><div class="stat-number"><?php echo count($inventory); ?></div><div>Material Types</div></div>
            </div>
            
            <!-- Receive New Materials Form -->
            <div class="card" id="receive">
                <div class="card-header">📥 Receive New Raw Materials</div>
                <div class="card-body">
                    <form method="POST">
                        <input type="hidden" name="action" value="receive_materials">
                        <input type="hidden" name="csrf_token" value="<?php echo csrf_token(); ?>">
                        <div class="form-row">
                            <div class="form-group">
                                <label>Receive Date *</label>
                                <input type="date" name="receive_date" class="form-control" value="<?php echo date('Y-m-d'); ?>" required>
                            </div>
                            <div class="form-group">
                                <label>Supplier *</label>
                                <select name="supplier_id" class="form-control" required>
                                    <option value="">Select Supplier</option>
                                    <?php foreach ($suppliers as $s): ?>
                                        <option value="<?php echo $s['id']; ?>"><?php echo htmlspecialchars($s['supplier_name']); ?> (<?php echo $s['country']; ?>)</option>
                                    <?php endforeach; ?>
                                </select>
                            </div>
                        </div>
                        <div class="form-row">
                            <div class="form-group">
                                <label>Material Name *</label>
                                <select name="material_name" class="form-control" required>
                                    <option value="">Select Material</option>
                                    <option value="Teff Flour (White)">Teff Flour (White)</option>
                                    <option value="Teff Flour (Red)">Teff Flour (Red)</option>
                                    <option value="Teff Grain (White)">Teff Grain (White)</option>
                                    <option value="Teff Grain (Red)">Teff Grain (Red)</option>
                                    <option value="Water">Water</option>
                                    <option value="Preservative Chemical">Preservative Chemical</option>
                                    <option value="Packaging Box (Export)">Packaging Box (Export)</option>
                                </select>
                            </div>
                            <div class="form-group">
                                <label>Quantity *</label>
                                <input type="number" name="quantity_received" step="0.01" class="form-control" required>
                            </div>
                            <div class="form-group">
                                <label>Unit</label>
                                <select name="unit" class="form-control">
                                    <option value="kg">kg</option>
                                    <option value="liter">liter</option>
                                    <option value="pcs">pcs</option>
                                </select>
                            </div>
                        </div>
                        <div class="form-row">
                            <div class="form-group">
                                <label>Batch Number</label>
                                <input type="text" name="batch_number" class="form-control" placeholder="Optional">
                            </div>
                            <div class="form-group">
                                <label>Invoice Number</label>
                                <input type="text" name="invoice_number" class="form-control" placeholder="Optional">
                            </div>
                            <div class="form-group">
                                <label>Cost per Unit (ETB)</label>
                                <input type="number" name="cost_per_unit" step="0.01" class="form-control">
                            </div>
                        </div>
                        <div class="form-group">
                            <label>Notes</label>
                            <textarea name="notes" class="form-control" rows="2"></textarea>
                        </div>
                        <button type="submit" class="btn btn-success">✅ Record Receiving</button>
                    </form>
                </div>
            </div>
            
            <!-- Transfer to Grinding Mill Form -->
            <div class="card" id="transfer">
                <div class="card-header">🔄 Transfer Materials to Grinding Mill</div>
                <div class="card-body">
                    <form method="POST">
                        <input type="hidden" name="action" value="transfer_to_grinding">
                        <input type="hidden" name="csrf_token" value="<?php echo csrf_token(); ?>">
                        <div class="form-row">
                            <div class="form-group">
                                <label>Transfer Date *</label>
                                <input type="date" name="transfer_date" class="form-control" value="<?php echo date('Y-m-d'); ?>" required>
                            </div>
                            <div class="form-group">
                                <label>Material *</label>
                                <select name="material_name" class="form-control" required>
                                    <option value="">Select Material</option>
                                    <?php foreach ($inventory as $inv): 
                                        if($inv['current_stock'] > 0 && (strpos($inv['material_name'], 'Teff') !== false || strpos($inv['material_name'], 'Grain') !== false)): ?>
                                        <option value="<?php echo $inv['material_name']; ?>"><?php echo $inv['material_name']; ?> (Stock: <?php echo $inv['current_stock']; ?> <?php echo $inv['unit']; ?>)</option>
                                    <?php endif; endforeach; ?>
                                </select>
                            </div>
                            <div class="form-group">
                                <label>Quantity (kg) *</label>
                                <input type="number" name="quantity_transferred" step="0.01" class="form-control" required>
                            </div>
                        </div>
                        <div class="form-group">
                            <label>Batch Reference</label>
                            <input type="text" name="batch_reference" class="form-control" placeholder="Optional reference">
                        </div>
                        <button type="submit" class="btn btn-primary">📤 Transfer to Grinding</button>
                    </form>
                </div>
            </div>
            
            <!-- Pending Transfers -->
            <?php if (count($pending_transfers) > 0): ?>
            <div class="card">
                <div class="card-header">⏳ Pending Transfers to Grinding Mill</div>
                <div class="card-body">
                    <div class="table-responsive">
                        <table class="table">
                            <thead><tr><th>Date</th><th>Material</th><th>Quantity</th><th>Status</th></tr></thead>
                            <tbody>
                                <?php foreach ($pending_transfers as $pt): ?>
                                <tr>
                                    <td><?php echo $pt['transfer_date']; ?></td>
                                    <td><?php echo $pt['material_name']; ?></td>
                                    <td><?php echo number_format($pt['quantity_transferred'], 2); ?> kg</td>
                                    <td><span class="badge badge-warning">Pending</span></td>
                                </tr>
                                <?php endforeach; ?>
                            </tbody>
                        </table>
                    </div>
                </div>
            </div>
            <?php endif; ?>
            
            <!-- Current Inventory -->
            <div class="card" id="inventory">
                <div class="card-header">📦 Current Raw Materials Inventory</div>
                <div class="card-body">
                    <div class="table-responsive">
                        <table class="table">
                            <thead>
                                <tr><th>Material</th><th>Current Stock</th><th>Unit</th><th>Reorder Level</th><th>Status</th>
                            </tr>
                            </thead>
                            <tbody>
                                <?php foreach ($inventory as $inv): 
                                    $status = $inv['current_stock'] <= $inv['reorder_level'] ? 'Low Stock' : 'Available';
                                    $badge = $status == 'Low Stock' ? 'badge-danger' : 'badge-success';
                                ?>
                                <tr>
                                    <td><?php echo $inv['material_name']; ?></td>
                                    <td><strong><?php echo number_format($inv['current_stock'], 2); ?></strong> <?php echo $inv['unit']; ?></td>
                                    <td><?php echo $inv['unit']; ?></td>
                                    <td><?php echo $inv['reorder_level']; ?> <?php echo $inv['unit']; ?></td>
                                    <td><span class="badge <?php echo $badge; ?>"><?php echo $status; ?></span></td>
                                </tr>
                                <?php endforeach; ?>
                            </tbody>
                        </table>
                    </div>
                </div>
            </div>
        </div>
        <script>
            document.getElementById('menuToggle')?.addEventListener('click', function() {
                document.getElementById('sidebar').classList.toggle('active');
            });
        </script>
    </body>
    </html>
    <?php
endif;

// =============================================================================
// PRODUCTION MANAGER DASHBOARD
// =============================================================================
if ($page === 'production_dashboard' && getUserRole() === 'production_manager'):
    $pending_receiving = db_get_all("
        SELECT r.*, s.supplier_name, u.full_name as received_by_name 
        FROM raw_material_receiving r 
        JOIN suppliers s ON r.supplier_id = s.id 
        JOIN users u ON r.received_by = u.id 
        WHERE r.status = 'pending' 
        ORDER BY r.receive_date DESC
    ");
    ?>
    <!DOCTYPE html>
    <html>
    <head>
        <title>Production Manager - ZLN Injera</title>
        <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
        <style>
            * { margin: 0; padding: 0; box-sizing: border-box; }
            body { font-family: 'Segoe UI', sans-serif; background: #f0f2f5; }
            .sidebar { width: 280px; background: #1a1a2e; color: white; position: fixed; height: 100vh; padding: 20px; }
            .main-content { margin-left: 280px; padding: 25px; }
            .header { background: white; padding: 20px; border-radius: 12px; margin-bottom: 20px; display: flex; justify-content: space-between; }
            .card { background: white; border-radius: 12px; margin-bottom: 20px; }
            .card-header { padding: 18px 25px; border-bottom: 2px solid #eee; font-weight: bold; }
            .card-body { padding: 20px; }
            table { width: 100%; border-collapse: collapse; }
            th, td { padding: 12px; text-align: left; border-bottom: 1px solid #eee; }
            th { background: #f8f9fa; }
            .btn { padding: 8px 16px; background: #27ae60; color: white; border: none; border-radius: 6px; cursor: pointer; }
            .btn-sm { padding: 5px 12px; font-size: 12px; }
            .badge { padding: 4px 12px; border-radius: 20px; font-size: 11px; background: #fff3cd; color: #856404; }
            .nav-item { display: block; padding: 12px 15px; color: white; text-decoration: none; border-radius: 8px; margin-bottom: 5px; }
            .nav-item:hover, .nav-item.active { background: #3498db; }
            @media (max-width: 768px) { .sidebar { transform: translateX(-100%); } .main-content { margin-left: 0; } }
        </style>
    </head>
    <body>
        <div class="sidebar">
            <div style="text-align:center; padding:20px 0;"><h2>🏭 ZLN Injera</h2><small>Production Manager</small></div>
            <nav>
                <a href="?page=production_dashboard" class="nav-item active"><span class="nav-icon">📊</span> Dashboard</a>
                <a href="?page=logout" class="nav-item"><span class="nav-icon">🚪</span> Logout</a>
            </nav>
        </div>
        <div class="main-content">
            <div class="header"><h1>🏭 Production Manager Dashboard</h1><div>Welcome, <?php echo $_SESSION['user']['full_name']; ?></div></div>
            <?php display_flash(); ?>
            
            <div class="card">
                <div class="card-header">⏳ Pending Material Approvals</div>
                <div class="card-body">
                    <?php if (count($pending_receiving) > 0): ?>
                    <div class="table-responsive">
                        <table class="table">
                            <thead>
                                <tr><th>Date</th><th>Supplier</th><th>Material</th><th>Quantity</th><th>Received By</th><th>Action</th>
                            </tr>
                            </thead>
                            <tbody>
                                <?php foreach ($pending_receiving as $pr): ?>
                                <form method="POST">
                                    <input type="hidden" name="action" value="approve_receiving">
                                    <input type="hidden" name="csrf_token" value="<?php echo csrf_token(); ?>">
                                    <input type="hidden" name="receiving_id" value="<?php echo $pr['id']; ?>">
                                    <tr>
                                        <td><?php echo $pr['receive_date']; ?></td>
                                        <td><?php echo htmlspecialchars($pr['supplier_name']); ?></td>
                                        <td><?php echo $pr['material_name']; ?></td>
                                        <td><?php echo number_format($pr['quantity_received'], 2); ?> <?php echo $pr['unit']; ?></td>
                                        <td><?php echo $pr['received_by_name']; ?></td>
                                        <td><button type="submit" class="btn btn-sm">✅ Approve</button></td>
                                    </tr>
                                </form>
                                <?php endforeach; ?>
                            </tbody>
                        </table>
                    </div>
                    <?php else: ?>
                    <p>No pending approvals.</p>
                    <?php endif; ?>
                </div>
            </div>
        </div>
    </body>
    </html>
    <?php
endif;

// =============================================================================
// GRINDING MANAGER DASHBOARD
// =============================================================================
if ($page === 'grinding_dashboard' && getUserRole() === 'grinding_manager'):
    $pending_transfers = db_get_all("SELECT * FROM material_transfer_to_grinding WHERE status = 'pending' ORDER BY transfer_date DESC");
    $pending_grinding = db_get_all("
        SELECT t.*, t.material_name, t.quantity_transferred 
        FROM material_transfer_to_grinding t 
        WHERE t.status = 'received' 
        AND NOT EXISTS (SELECT 1 FROM grinding_production g WHERE g.transfer_id = t.id)
        ORDER BY t.transfer_date DESC
    ");
    ?>
    <!DOCTYPE html>
    <html>
    <head>
        <title>Grinding Manager - ZLN Injera</title>
        <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
        <style>
            * { margin: 0; padding: 0; box-sizing: border-box; }
            body { font-family: 'Segoe UI', sans-serif; background: #f0f2f5; }
            .sidebar { width: 280px; background: #1a1a2e; color: white; position: fixed; height: 100vh; padding: 20px; }
            .main-content { margin-left: 280px; padding: 25px; }
            .header { background: white; padding: 20px; border-radius: 12px; margin-bottom: 20px; display: flex; justify-content: space-between; }
            .card { background: white; border-radius: 12px; margin-bottom: 20px; }
            .card-header { padding: 18px 25px; border-bottom: 2px solid #eee; font-weight: bold; }
            .card-body { padding: 20px; }
            .form-group { margin-bottom: 15px; }
            .form-control { width: 100%; padding: 10px; border: 2px solid #ddd; border-radius: 6px; }
            .form-row { display: flex; gap: 15px; flex-wrap: wrap; }
            .btn { padding: 10px 20px; background: #3498db; color: white; border: none; border-radius: 6px; cursor: pointer; }
            .btn-success { background: #27ae60; }
            table { width: 100%; border-collapse: collapse; }
            th, td { padding: 12px; text-align: left; border-bottom: 1px solid #eee; }
            th { background: #f8f9fa; }
            .badge { padding: 4px 12px; border-radius: 20px; font-size: 11px; background: #fff3cd; color: #856404; }
            .nav-item { display: block; padding: 12px 15px; color: white; text-decoration: none; border-radius: 8px; margin-bottom: 5px; }
            .nav-item:hover, .nav-item.active { background: #3498db; }
            @media (max-width: 768px) { .sidebar { transform: translateX(-100%); } .main-content { margin-left: 0; } }
        </style>
    </head>
    <body>
        <div class="sidebar">
            <div style="text-align:center; padding:20px 0;"><h2>🔄 ZLN Injera</h2><small>Grinding Manager</small></div>
            <nav>
                <a href="?page=grinding_dashboard" class="nav-item active"><span class="nav-icon">📊</span> Dashboard</a>
                <a href="?page=logout" class="nav-item"><span class="nav-icon">🚪</span> Logout</a>
            </nav>
        </div>
        <div class="main-content">
            <div class="header"><h1>🔄 Grinding Manager Dashboard</h1><div>Welcome, <?php echo $_SESSION['user']['full_name']; ?></div></div>
            <?php display_flash(); ?>
            
            <div class="card">
                <div class="card-header">📥 Pending Material Receiving from Store</div>
                <div class="card-body">
                    <?php if (count($pending_transfers) > 0): ?>
                    <div class="table-responsive">
                        <table class="table">
                            <thead><tr><th>Date</th><th>Material</th><th>Quantity (kg)</th><th>Action</th></tr></thead>
                            <tbody>
                                <?php foreach ($pending_transfers as $t): ?>
                                <form method="POST">
                                    <input type="hidden" name="action" value="receive_for_grinding">
                                    <input type="hidden" name="csrf_token" value="<?php echo csrf_token(); ?>">
                                    <input type="hidden" name="transfer_id" value="<?php echo $t['id']; ?>">
                                    <tr>
                                        <td><?php echo $t['transfer_date']; ?></td>
                                        <td><?php echo $t['material_name']; ?></td>
                                        <td><?php echo $t['quantity_transferred']; ?> kg</td>
                                        <td>
                                            <input type="number" name="received_quantity" value="<?php echo $t['quantity_transferred']; ?>" step="0.01" style="width:100px; padding:5px;" required>
                                            <button type="submit" class="btn btn-success" style="padding:5px 12px;">✅ Receive</button>
                                        </td>
                                    </table>
                                </form>
                                <?php endforeach; ?>
                            </tbody>
                        </table>
                    </div>
                    <?php else: ?>
                    <p>No pending transfers.</p>
                    <?php endif; ?>
                </div>
            </div>
            
            <div class="card">
                <div class="card-header">🔄 Record Grinding Production</div>
                <div class="card-body">
                    <?php if (count($pending_grinding) > 0): ?>
                    <div class="table-responsive">
                        <table class="table">
                            <thead><tr><th>Date</th><th>Material</th><th>Quantity (kg)</th><th>Flour Produced</th><th>Waste</th><th>Action</th></tr></thead>
                            <tbody>
                                <?php foreach ($pending_grinding as $g): ?>
                                <form method="POST">
                                    <input type="hidden" name="action" value="record_grinding">
                                    <input type="hidden" name="csrf_token" value="<?php echo csrf_token(); ?>">
                                    <input type="hidden" name="transfer_id" value="<?php echo $g['id']; ?>">
                                    <input type="hidden" name="teff_quantity" value="<?php echo $g['quantity_transferred']; ?>">
                                    <tr>
                                        <td><?php echo $g['transfer_date']; ?></td>
                                        <td><?php echo $g['material_name']; ?></td>
                                        <td><?php echo $g['quantity_transferred']; ?> kg</td>
                                        <td><input type="number" name="flour_produced" placeholder="Flour (kg)" step="0.01" style="width:100px;" required></td>
                                        <td><input type="number" name="waste" placeholder="Waste" step="0.01" style="width:80px;" value="0"></td>
                                        <td><button type="submit" class="btn btn-success" style="padding:5px 12px;">✅ Record</button></td>
                                    </tr>
                                </form>
                                <?php endforeach; ?>
                            </tbody>
                        </table>
                    </div>
                    <?php else: ?>
                    <p>No materials ready for grinding.</p>
                    <?php endif; ?>
                </div>
            </div>
        </div>
    </body>
    </html>
    <?php
endif;

// =============================================================================
// FLOUR MANAGER DASHBOARD
// =============================================================================
if ($page === 'flour_dashboard' && getUserRole() === 'flour_manager'):
    $pending_flour = db_get_all("
        SELECT f.*, g.flour_produced 
        FROM flour_transfer_to_classification f 
        JOIN grinding_production g ON f.grinding_production_id = g.id 
        WHERE f.status = 'pending'
    ");
    $inventory = db_get_all("SELECT * FROM flour_inventory");
    ?>
    <!DOCTYPE html>
    <html>
    <head>
        <title>Flour Manager - ZLN Injera</title>
        <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
        <style>
            * { margin: 0; padding: 0; box-sizing: border-box; }
            body { font-family: 'Segoe UI', sans-serif; background: #f0f2f5; }
            .sidebar { width: 280px; background: #1a1a2e; color: white; position: fixed; height: 100vh; padding: 20px; }
            .main-content { margin-left: 280px; padding: 25px; }
            .header { background: white; padding: 20px; border-radius: 12px; margin-bottom: 20px; display: flex; justify-content: space-between; }
            .card { background: white; border-radius: 12px; margin-bottom: 20px; }
            .card-header { padding: 18px 25px; border-bottom: 2px solid #eee; font-weight: bold; }
            .card-body { padding: 20px; }
            .form-group { margin-bottom: 15px; }
            .form-control { width: 100%; padding: 10px; border: 2px solid #ddd; border-radius: 6px; }
            .form-row { display: flex; gap: 15px; flex-wrap: wrap; }
            .btn { padding: 10px 20px; background: #3498db; color: white; border: none; border-radius: 6px; cursor: pointer; }
            .btn-success { background: #27ae60; }
            .btn-warning { background: #f39c12; }
            table { width: 100%; border-collapse: collapse; }
            th, td { padding: 12px; text-align: left; border-bottom: 1px solid #eee; }
            th { background: #f8f9fa; }
            .badge { padding: 4px 12px; border-radius: 20px; font-size: 11px; background: #fff3cd; color: #856404; }
            .nav-item { display: block; padding: 12px 15px; color: white; text-decoration: none; border-radius: 8px; margin-bottom: 5px; }
            .nav-item:hover, .nav-item.active { background: #3498db; }
            @media (max-width: 768px) { .sidebar { transform: translateX(-100%); } .main-content { margin-left: 0; } }
        </style>
    </head>
    <body>
        <div class="sidebar">
            <div style="text-align:center; padding:20px 0;"><h2>🌾 ZLN Injera</h2><small>Flour Manager</small></div>
            <nav>
                <a href="?page=flour_dashboard" class="nav-item active"><span class="nav-icon">📊</span> Dashboard</a>
                <a href="?page=logout" class="nav-item"><span class="nav-icon">🚪</span> Logout</a>
            </nav>
        </div>
        <div class="main-content">
            <div class="header"><h1>🌾 Flour Manager Dashboard</h1><div>Welcome, <?php echo $_SESSION['user']['full_name']; ?></div></div>
            <?php display_flash(); ?>
            
            <div class="card">
                <div class="card-header">📥 Receive Flour from Grinding Mill</div>
                <div class="card-body">
                    <?php if (count($pending_flour) > 0): ?>
                    <div class="table-responsive">
                        <table class="table">
                            <thead><tr><th>Date</th><th>Flour Quantity (kg)</th><th>Quality Grade</th><th>Action</th></tr></thead>
                            <tbody>
                                <?php foreach ($pending_flour as $f): ?>
                                <form method="POST">
                                    <input type="hidden" name="action" value="receive_flour">
                                    <input type="hidden" name="csrf_token" value="<?php echo csrf_token(); ?>">
                                    <input type="hidden" name="transfer_id" value="<?php echo $f['id']; ?>">
                                    <tr>
                                        <td><?php echo $f['transfer_date']; ?></td>
                                        <td><?php echo $f['flour_quantity']; ?> kg</td>
                                        <td>
                                            <select name="quality_grade" required>
                                                <option value="Grade_1">Grade 1</option>
                                                <option value="Grade_2">Grade 2</option>
                                                <option value="Grade_3">Grade 3</option>
                                            </select>
                                        </td>
                                        <td>
                                            <input type="number" name="received_quantity" value="<?php echo $f['flour_quantity']; ?>" step="0.01" style="width:100px;" required>
                                            <button type="submit" class="btn btn-success">✅ Receive</button>
                                        </td>
                                    </tr>
                                </form>
                                <?php endforeach; ?>
                            </tbody>
                        </table>
                    </div>
                    <?php else: ?>
                    <p>No pending flour transfers.</p>
                    <?php endif; ?>
                </div>
            </div>
            
            <div class="card">
                <div class="card-header">📦 Flour Inventory</div>
                <div class="card-body">
                    <div class="table-responsive">
                        <table class="table">
                            <thead><tr><th>Flour Type</th><th>Current Stock (kg)</th><th>Quality</th></tr></thead>
                            <tbody>
                                <?php foreach ($inventory as $inv): ?>
                                <tr><td><?php echo $inv['flour_type']; ?></td><td><strong><?php echo number_format($inv['current_stock'], 2); ?></strong> kg</td><td><?php echo $inv['quality_grade']; ?></td></tr>
                                <?php endforeach; ?>
                            </tbody>
                        </table>
                    </div>
                </div>
            </div>
            
            <div class="card">
                <div class="card-header">📤 Release Flour to Baking Department</div>
                <div class="card-body">
                    <form method="POST">
                        <input type="hidden" name="action" value="release_flour_to_baking">
                        <input type="hidden" name="csrf_token" value="<?php echo csrf_token(); ?>">
                        <div class="form-row">
                            <div class="form-group"><label>Flour Type</label><select name="flour_type" class="form-control" required><option value="White Teff Flour">White Teff Flour</option><option value="Red Teff Flour">Red Teff Flour</option><option value="Mixed Teff Flour">Mixed Teff Flour</option></select></div>
                            <div class="form-group"><label>Quantity (kg)</label><input type="number" name="quantity" step="0.01" class="form-control" required></div>
                        </div>
                        <button type="submit" class="btn btn-warning">📤 Release to Baking</button>
                    </form>
                </div>
            </div>
        </div>
    </body>
    </html>
    <?php
endif;

// =============================================================================
// BAKING MANAGER DASHBOARD
// =============================================================================
if ($page === 'baking_dashboard' && getUserRole() === 'baking_manager'):
    $pending_flour = db_get_all("SELECT * FROM flour_release_to_baking WHERE status = 'pending' ORDER BY release_date DESC");
    $pending_baking = db_get_all("
        SELECT fr.*, fr.flour_type, fr.quantity_released 
        FROM flour_release_to_baking fr 
        WHERE fr.status = 'received' 
        AND NOT EXISTS (SELECT 1 FROM baking_production b WHERE b.flour_release_id = fr.id)
    ");
    ?>
    <!DOCTYPE html>
    <html>
    <head>
        <title>Baking Manager - ZLN Injera</title>
        <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
        <style>
            * { margin: 0; padding: 0; box-sizing: border-box; }
            body { font-family: 'Segoe UI', sans-serif; background: #f0f2f5; }
            .sidebar { width: 280px; background: #1a1a2e; color: white; position: fixed; height: 100vh; padding: 20px; }
            .main-content { margin-left: 280px; padding: 25px; }
            .header { background: white; padding: 20px; border-radius: 12px; margin-bottom: 20px; display: flex; justify-content: space-between; }
            .card { background: white; border-radius: 12px; margin-bottom: 20px; }
            .card-header { padding: 18px 25px; border-bottom: 2px solid #eee; font-weight: bold; }
            .card-body { padding: 20px; }
            .form-group { margin-bottom: 15px; }
            .form-control { width: 100%; padding: 10px; border: 2px solid #ddd; border-radius: 6px; }
            .form-row { display: flex; gap: 15px; flex-wrap: wrap; }
            .btn { padding: 10px 20px; background: #3498db; color: white; border: none; border-radius: 6px; cursor: pointer; }
            .btn-success { background: #27ae60; }
            .btn-warning { background: #f39c12; }
            table { width: 100%; border-collapse: collapse; }
            th, td { padding: 12px; text-align: left; border-bottom: 1px solid #eee; }
            th { background: #f8f9fa; }
            .badge { padding: 4px 12px; border-radius: 20px; font-size: 11px; background: #fff3cd; color: #856404; }
            .nav-item { display: block; padding: 12px 15px; color: white; text-decoration: none; border-radius: 8px; margin-bottom: 5px; }
            .nav-item:hover, .nav-item.active { background: #3498db; }
            @media (max-width: 768px) { .sidebar { transform: translateX(-100%); } .main-content { margin-left: 0; } }
        </style>
    </head>
    <body>
        <div class="sidebar">
            <div style="text-align:center; padding:20px 0;"><h2>🍞 ZLN Injera</h2><small>Baking Manager</small></div>
            <nav>
                <a href="?page=baking_dashboard" class="nav-item active"><span class="nav-icon">📊</span> Dashboard</a>
                <a href="?page=logout" class="nav-item"><span class="nav-icon">🚪</span> Logout</a>
            </nav>
        </div>
        <div class="main-content">
            <div class="header"><h1>🍞 Baking Manager Dashboard</h1><div>Welcome, <?php echo $_SESSION['user']['full_name']; ?></div></div>
            <?php display_flash(); ?>
            
            <div class="card">
                <div class="card-header">📥 Receive Flour from Flour Manager</div>
                <div class="card-body">
                    <?php if (count($pending_flour) > 0): ?>
                    <div class="table-responsive">
                        <table class="table">
                            <thead><tr><th>Release Date</th><th>Flour Type</th><th>Quantity (kg)</th><th>Action</th></tr></thead>
                            <tbody>
                                <?php foreach ($pending_flour as $f): ?>
                                <form method="POST">
                                    <input type="hidden" name="action" value="receive_flour_for_baking">
                                    <input type="hidden" name="csrf_token" value="<?php echo csrf_token(); ?>">
                                    <input type="hidden" name="release_id" value="<?php echo $f['id']; ?>">
                                    <tr>
                                        <td><?php echo $f['release_date']; ?></td>
                                        <td><?php echo $f['flour_type']; ?></td>
                                        <td><?php echo $f['quantity_released']; ?> kg</td>
                                        <td>
                                            <input type="number" name="received_quantity" value="<?php echo $f['quantity_released']; ?>" step="0.01" style="width:100px;" required>
                                            <button type="submit" class="btn btn-success">✅ Receive</button>
                                        </td>
                                    </tr>
                                </form>
                                <?php endforeach; ?>
                            </tbody>
                        </table>
                    </div>
                    <?php else: ?>
                    <p>No pending flour releases.</p>
                    <?php endif; ?>
                </div>
            </div>
            
            <div class="card">
                <div class="card-header">🍞 Record Daily Baking Production</div>
                <div class="card-body">
                    <?php if (count($pending_baking) > 0): ?>
                    <div class="table-responsive">
                        <table class="table">
                            <thead><tr><th>Release Date</th><th>Flour Type</th><th>Quantity (kg)</th><th>Shift</th><th>Injera Produced</th><th>Consumed</th><th>Wasted</th><th>Workers</th><th>Quality</th><th>Action</th></tr></thead>
                            <tbody>
                                <?php foreach ($pending_baking as $b): ?>
                                <form method="POST">
                                    <input type="hidden" name="action" value="record_baking">
                                    <input type="hidden" name="csrf_token" value="<?php echo csrf_token(); ?>">
                                    <input type="hidden" name="release_id" value="<?php echo $b['id']; ?>">
                                    <input type="hidden" name="flour_quantity" value="<?php echo $b['quantity_released']; ?>">
                                    <tr>
                                        <td><?php echo $b['release_date']; ?></td>
                                        <td><?php echo $b['flour_type']; ?></td>
                                        <td><?php echo $b['quantity_released']; ?> kg</td>
                                        <td><select name="shift"><option value="Day">Day</option><option value="Night">Night</option></select></td>
                                        <td><input type="number" name="injera_produced" placeholder="# Injera" style="width:90px;" required></td>
                                        <td><input type="number" name="quantity_consumed" value="0" style="width:70px;"></td>
                                        <td><input type="number" name="quantity_wasted" value="0" style="width:70px;"></td>
                                        <td><input type="number" name="workers" value="0" style="width:60px;"></td>
                                        <td><select name="quality_rating"><option value="Excellent">Excellent</option><option value="Good">Good</option><option value="Average">Average</option></select></td>
                                        <td><button type="submit" class="btn btn-warning">✅ Record</button></td>
                                    </tr>
                                </form>
                                <?php endforeach; ?>
                            </tbody>
                        </table>
                    </div>
                    <?php else: ?>
                    <p>No flour available for baking. Please wait for flour release.</p>
                    <?php endif; ?>
                </div>
            </div>
        </div>
    </body>
    </html>
    <?php
endif;

// =============================================================================
// PACKING MANAGER DASHBOARD
// =============================================================================
if ($page === 'packing_dashboard' && getUserRole() === 'packing_manager'):
    $pending_injera = db_get_all("
        SELECT i.*, b.flour_type, b.quality_rating, b.production_date 
        FROM injera_transfer_to_packing i 
        JOIN baking_production b ON i.baking_production_id = b.id 
        WHERE i.status = 'pending'
        ORDER BY i.transfer_date DESC
    ");
    
    $pending_packing = db_get_all("
        SELECT i.*, b.flour_type, b.quality_rating 
        FROM injera_transfer_to_packing i 
        JOIN baking_production b ON i.baking_production_id = b.id 
        WHERE i.status = 'received' 
        AND NOT EXISTS (SELECT 1 FROM packing_process p WHERE p.transfer_id = i.id)
    ");
    ?>
    <!DOCTYPE html>
    <html>
    <head>
        <title>Packing Manager - ZLN Injera</title>
        <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
        <style>
            * { margin: 0; padding: 0; box-sizing: border-box; }
            body { font-family: 'Segoe UI', sans-serif; background: #f0f2f5; }
            .sidebar { width: 280px; background: #1a1a2e; color: white; position: fixed; height: 100vh; padding: 20px; }
            .main-content { margin-left: 280px; padding: 25px; }
            .header { background: white; padding: 20px; border-radius: 12px; margin-bottom: 20px; display: flex; justify-content: space-between; }
            .card { background: white; border-radius: 12px; margin-bottom: 20px; }
            .card-header { padding: 18px 25px; border-bottom: 2px solid #eee; font-weight: bold; }
            .card-body { padding: 20px; }
            .form-group { margin-bottom: 15px; }
            .form-control { width: 100%; padding: 10px; border: 2px solid #ddd; border-radius: 6px; }
            .form-row { display: flex; gap: 15px; flex-wrap: wrap; }
            .btn { padding: 10px 20px; background: #3498db; color: white; border: none; border-radius: 6px; cursor: pointer; }
            .btn-success { background: #27ae60; }
            .btn-warning { background: #f39c12; }
            table { width: 100%; border-collapse: collapse; }
            th, td { padding: 12px; text-align: left; border-bottom: 1px solid #eee; }
            th { background: #f8f9fa; }
            .badge { padding: 4px 12px; border-radius: 20px; font-size: 11px; background: #fff3cd; color: #856404; }
            .nav-item { display: block; padding: 12px 15px; color: white; text-decoration: none; border-radius: 8px; margin-bottom: 5px; }
            .nav-item:hover, .nav-item.active { background: #3498db; }
            @media (max-width: 768px) { .sidebar { transform: translateX(-100%); } .main-content { margin-left: 0; } }
        </style>
    </head>
    <body>
        <div class="sidebar">
            <div style="text-align:center; padding:20px 0;"><h2>📦 ZLN Injera</h2><small>Packing Manager</small></div>
            <nav>
                <a href="?page=packing_dashboard" class="nav-item active"><span class="nav-icon">📊</span> Dashboard</a>
                <a href="?page=logout" class="nav-item"><span class="nav-icon">🚪</span> Logout</a>
            </nav>
        </div>
        <div class="main-content">
            <div class="header"><h1>📦 Packing Manager Dashboard</h1><div>Welcome, <?php echo $_SESSION['user']['full_name']; ?></div></div>
            <?php display_flash(); ?>
            
            <div class="card">
                <div class="card-header">📥 Receive Injera from Baking Department</div>
                <div class="card-body">
                    <?php if (count($pending_injera) > 0): ?>
                    <div class="table-responsive">
                        <table class="table">
                            <thead><tr><th>Transfer Date</th><th>Production Date</th><th>Flour Type</th><th>Quality</th><th>Injera (#)</th><th>Action</th></tr></thead>
                            <tbody>
                                <?php foreach ($pending_injera as $i): ?>
                                <form method="POST">
                                    <input type="hidden" name="action" value="receive_injera_for_packing">
                                    <input type="hidden" name="csrf_token" value="<?php echo csrf_token(); ?>">
                                    <input type="hidden" name="transfer_id" value="<?php echo $i['id']; ?>">
                                    <tr>
                                        <td><?php echo $i['transfer_date']; ?></td>
                                        <td><?php echo $i['production_date']; ?></td>
                                        <td><?php echo $i['flour_type']; ?></td>
                                        <td><span class="badge"><?php echo $i['quality_rating']; ?></span></td>
                                        <td><?php echo number_format($i['quantity_injera']); ?> pcs\n                                        <td>
                                            <input type="number" name="received_quantity" value="<?php echo $i['quantity_injera']; ?>" style="width:80px;" required>
                                            <button type="submit" class="btn btn-success">✅ Receive</button>
                                        </td>
                                    </tr>
                                </form>
                                <?php endforeach; ?>
                            </tbody>
                        </table>
                    </div>
                    <?php else: ?>
                    <p>No pending injera transfers.</p>
                    <?php endif; ?>
                </div>
            </div>
            
            <div class="card">
                <div class="card-header">📦 Pack Injera into Cartons</div>
                <div class="card-body">
                    <?php if (count($pending_packing) > 0): ?>
                    <div class="table-responsive">
                        <table class="table">
                            <thead><tr><th>Transfer Date</th><th>Injera Received</th><th>Cartons (48 pcs each)</th><th>Serial Start</th><th>Action</th></tr></thead>
                            <tbody>
                                <?php foreach ($pending_packing as $p): 
                                    $cartons_needed = ceil($p['received_quantity'] / 48);
                                ?>
                                <form method="POST">
                                    <input type="hidden" name="action" value="record_packing">
                                    <input type="hidden" name="csrf_token" value="<?php echo csrf_token(); ?>">
                                    <input type="hidden" name="transfer_id" value="<?php echo $p['id']; ?>">
                                    <tr>
                                        <td><?php echo $p['transfer_date']; ?></td>
                                        <td><?php echo number_format($p['received_quantity']); ?> pcs (<?php echo $cartons_needed; ?> cartons needed)
                                                                                <td><input type="number" name="cartons" value="<?php echo $cartons_needed; ?>" style="width:80px;" required></td>
                                        <td><input type="text" name="serial_start" placeholder="Serial #" style="width:100px;">\n                                        <td><button type="submit" class="btn btn-warning">📦 Pack</button></td>
                                    </tr>
                                </form>
                                <?php endforeach; ?>
                            </tbody>
                        </table>
                    </div>
                    <?php else: ?>
                    <p>No injera ready for packing.</p>
                    <?php endif; ?>
                </div>
            </div>
        </div>
    </body>
    </html>
    <?php
endif;

// =============================================================================
// COMPANY HEAD DASHBOARD
// =============================================================================
if ($page === 'company_dashboard' && getUserRole() === 'company_head'):
    $stats = db_get_row("
        SELECT 
            (SELECT COALESCE(SUM(quantity_received), 0) FROM raw_material_receiving WHERE status = 'approved') as total_raw_received,
            (SELECT COALESCE(SUM(flour_produced), 0) FROM grinding_production) as total_flour_produced,
            (SELECT COALESCE(SUM(injera_produced), 0) FROM baking_production) as total_injera_produced,
            (SELECT COALESCE(SUM(number_of_cartons), 0) FROM packing_process) as total_cartons_packed,
            (SELECT COUNT(*) FROM raw_material_receiving WHERE status = 'pending') as pending_receiving,
            (SELECT COUNT(*) FROM material_transfer_to_grinding WHERE status = 'pending') as pending_transfers,
            (SELECT COUNT(*) FROM export_orders) as total_exports
    ");
    $recent_activities = db_get_all("SELECT a.*, u.full_name, u.role FROM activity_log a JOIN users u ON a.user_id = u.id ORDER BY a.created_at DESC LIMIT 20");
    $recent_production = db_get_all("SELECT production_date, shift, flour_type, injera_produced, quality_rating FROM baking_production ORDER BY production_date DESC LIMIT 10");
    ?>
    <!DOCTYPE html>
    <html>
    <head>
        <title>Company Dashboard - ZLN Injera</title>
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
        <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
        <style>
            * { margin: 0; padding: 0; box-sizing: border-box; }
            body { font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; background: #f0f2f5; }
            .sidebar { width: 280px; background: #1a1a2e; color: white; position: fixed; height: 100vh; padding: 20px; overflow-y: auto; }
            .main-content { margin-left: 280px; padding: 25px; }
            .header { background: white; padding: 20px; border-radius: 12px; margin-bottom: 20px; display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; }
            .header h1 { color: #2c3e50; font-size: 1.8rem; }
            .stats-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 20px; margin-bottom: 30px; }
            .stat-card { background: white; padding: 20px; border-radius: 12px; text-align: center; box-shadow: 0 2px 10px rgba(0,0,0,0.05); border-left: 4px solid #3498db; }
            .stat-number { font-size: 2rem; font-weight: bold; color: #3498db; }
            .stat-title { color: #7f8c8d; font-size: 0.8rem; margin-top: 5px; }
            .card { background: white; border-radius: 12px; margin-bottom: 20px; overflow: hidden; }
            .card-header { padding: 18px 25px; border-bottom: 2px solid #eee; font-weight: bold; }
            .card-body { padding: 20px; }
            .table-responsive { overflow-x: auto; }
            table { width: 100%; border-collapse: collapse; }
            th, td { padding: 12px; text-align: left; border-bottom: 1px solid #eee; }
            th { background: #f8f9fa; font-weight: 600; }
            .badge { padding: 4px 12px; border-radius: 20px; font-size: 11px; font-weight: 600; }
            .badge-success { background: #d4edda; color: #155724; }
            .badge-warning { background: #fff3cd; color: #856404; }
            .badge-info { background: #d1ecf1; color: #0c5460; }
            .nav-item { display: block; padding: 12px 15px; color: white; text-decoration: none; border-radius: 8px; margin-bottom: 5px; }
            .nav-item:hover, .nav-item.active { background: #3498db; }
            .nav-icon { margin-right: 12px; }
            .alert { padding: 12px 15px; border-radius: 8px; margin-bottom: 20px; }
            .alert-success { background: #d4edda; color: #155724; border: 1px solid #c3e6cb; }
            @media (max-width: 768px) { .sidebar { transform: translateX(-100%); position: fixed; z-index: 1000; transition: transform 0.3s; } .sidebar.active { transform: translateX(0); } .main-content { margin-left: 0; } .mobile-menu-toggle { display: block; position: fixed; top: 15px; left: 15px; z-index: 1001; background: #3498db; color: white; border: none; border-radius: 8px; padding: 10px 15px; cursor: pointer; } }
            .mobile-menu-toggle { display: none; }
        </style>
    </head>
    <body>
        <button class="mobile-menu-toggle" id="menuToggle">☰ Menu</button>
        <div class="sidebar" id="sidebar">
            <div style="text-align:center; padding:20px 0;"><h2>🍽️ ZLN Injera</h2><small>Company Head</small></div>
            <nav>
                <a href="?page=company_dashboard" class="nav-item active"><span class="nav-icon">📊</span> Dashboard</a>
                <a href="?page=all_receiving" class="nav-item"><span class="nav-icon">📥</span> All Receiving</a>
                <a href="?page=all_transfers" class="nav-item"><span class="nav-icon">🔄</span> All Transfers</a>
                <a href="?page=all_production" class="nav-item"><span class="nav-icon">🏭</span> All Production</a>
                <a href="?page=export_orders" class="nav-item"><span class="nav-icon">🚢</span> Export Orders</a>
                <a href="?page=inventory_summary" class="nav-item"><span class="nav-icon">📦</span> Inventory</a>
                <a href="?page=logout" class="nav-item"><span class="nav-icon">🚪</span> Logout</a>
            </nav>
        </div>
        <div class="main-content">
            <div class="header"><h1>Company Dashboard</h1><div>Welcome, <?php echo htmlspecialchars($_SESSION['user']['full_name']); ?></div></div>
            <?php display_flash(); ?>
            <div class="stats-grid">
                <div class="stat-card"><div class="stat-number"><?php echo number_format($stats['total_raw_received'] ?? 0); ?> kg</div><div class="stat-title">Raw Materials Received</div></div>
                <div class="stat-card"><div class="stat-number"><?php echo number_format($stats['total_flour_produced'] ?? 0); ?> kg</div><div class="stat-title">Flour Produced</div></div>
                <div class="stat-card"><div class="stat-number"><?php echo number_format($stats['total_injera_produced'] ?? 0); ?></div><div class="stat-title">Injera Produced</div></div>
                <div class="stat-card"><div class="stat-number"><?php echo number_format($stats['total_cartons_packed'] ?? 0); ?></div><div class="stat-title">Cartons Packed</div></div>
                <div class="stat-card"><div class="stat-number"><?php echo $stats['pending_receiving'] ?? 0; ?></div><div class="stat-title">Pending Approval</div></div>
                <div class="stat-card"><div class="stat-number"><?php echo $stats['pending_transfers'] ?? 0; ?></div><div class="stat-title">Pending Transfers</div></div>
            </div>
            <div class="card"><div class="card-header">🍞 Recent Production</div><div class="card-body"><?php if(count($recent_production)>0): ?><div class="table-responsive"><table class="table"><thead><tr><th>Date</th><th>Shift</th><th>Flour Type</th><th>Injera Produced</th><th>Quality</th></tr></thead><tbody><?php foreach($recent_production as $p): ?><tr><td><?php echo $p['production_date']; ?></td><td><span class="badge badge-info"><?php echo $p['shift']; ?></span></td><td><?php echo $p['flour_type']; ?></td><td><?php echo number_format($p['injera_produced']); ?> pcs</td><td><span class="badge badge-success"><?php echo $p['quality_rating']; ?></span></td></tr><?php endforeach; ?></tbody></table></div><?php else: ?><p>No production records yet.</p><?php endif; ?></div></div>
            <div class="card"><div class="card-header">📋 Recent Activity Log</div><div class="card-body"><?php if(count($recent_activities)>0): ?><div class="table-responsive"><table class="table"><thead><tr><th>Time</th><th>User</th><th>Role</th><th>Action</th><th>Details</th></tr></thead><tbody><?php foreach($recent_activities as $act): ?><tr><td><?php echo date('Y-m-d H:i', strtotime($act['created_at'])); ?></td><td><?php echo htmlspecialchars($act['full_name']); ?></td><td><span class="badge badge-info"><?php echo str_replace('_',' ',$act['role']); ?></span></td><td><?php echo htmlspecialchars($act['action']); ?></td><td><?php echo htmlspecialchars($act['details'] ?? ''); ?></td></tr><?php endforeach; ?></tbody></table></div><?php else: ?><p>No activities recorded yet.</p><?php endif; ?></div></div>
        </div>
        <script>document.getElementById('menuToggle')?.addEventListener('click',function(){document.getElementById('sidebar').classList.toggle('active');});</script>
    </body>
    </html>
    <?php
endif;

// =============================================================================
// ALL RECEIVING PAGE
// =============================================================================
if ($page === 'all_receiving' && getUserRole() === 'company_head'):
    $receivings = db_get_all("SELECT r.*, s.supplier_name, u.full_name as received_by_name FROM raw_material_receiving r JOIN suppliers s ON r.supplier_id = s.id JOIN users u ON r.received_by = u.id ORDER BY r.receive_date DESC");
    ?>
    <!DOCTYPE html>
    <html>
    <head><title>All Receiving - ZLN Injera</title><link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css"><style>*{margin:0;padding:0;box-sizing:border-box;}body{font-family:'Segoe UI',sans-serif;background:#f0f2f5;}.sidebar{width:280px;background:#1a1a2e;color:white;position:fixed;height:100vh;padding:20px;}.main-content{margin-left:280px;padding:25px;}.header{background:white;padding:20px;border-radius:12px;margin-bottom:20px;display:flex;justify-content:space-between;}.card{background:white;border-radius:12px;margin-bottom:20px;}.card-header{padding:18px 25px;border-bottom:2px solid #eee;font-weight:bold;}.card-body{padding:20px;}table{width:100%;border-collapse:collapse;}th,td{padding:12px;text-align:left;border-bottom:1px solid #eee;}th{background:#f8f9fa;}.badge{padding:4px 12px;border-radius:20px;font-size:11px;}.badge-success{background:#d4edda;color:#155724;}.badge-warning{background:#fff3cd;color:#856404;}.nav-item{display:block;padding:12px 15px;color:white;text-decoration:none;border-radius:8px;margin-bottom:5px;}.nav-item:hover,.nav-item.active{background:#3498db;}.nav-icon{margin-right:12px;}@media(max-width:768px){.sidebar{transform:translateX(-100%);}.main-content{margin-left:0;}}</style></head>
    <body><div class="sidebar"><div style="text-align:center;padding:20px 0;"><h2>🍽️ ZLN Injera</h2><small>Company Head</small></div><nav><a href="?page=company_dashboard" class="nav-item"><span class="nav-icon">📊</span> Dashboard</a><a href="?page=all_receiving" class="nav-item active"><span class="nav-icon">📥</span> All Receiving</a><a href="?page=all_transfers" class="nav-item"><span class="nav-icon">🔄</span> All Transfers</a><a href="?page=all_production" class="nav-item"><span class="nav-icon">🏭</span> All Production</a><a href="?page=export_orders" class="nav-item"><span class="nav-icon">🚢</span> Export Orders</a><a href="?page=inventory_summary" class="nav-item"><span class="nav-icon">📦</span> Inventory</a><a href="?page=logout" class="nav-item"><span class="nav-icon">🚪</span> Logout</a></nav></div><div class="main-content"><div class="header"><h1>📥 All Raw Material Receiving</h1><div>Welcome, <?php echo $_SESSION['user']['full_name']; ?></div></div><?php display_flash(); ?><div class="card"><div class="card-header">Receiving History</div><div class="card-body"><div class="table-responsive"><table class="table"><thead><tr><th>Date</th><th>Supplier</th><th>Material</th><th>Quantity</th><th>Unit</th><th>Batch #</th><th>Status</th><th>Received By</th></tr></thead><tbody><?php foreach($receivings as $r): ?><tr><td><?php echo $r['receive_date']; ?></td><td><?php echo htmlspecialchars($r['supplier_name']); ?></td><td><?php echo $r['material_name']; ?></td><td><?php echo number_format($r['quantity_received'],2); ?></td><td><?php echo $r['unit']; ?></td><td><?php echo $r['batch_number'] ?? '-'; ?></td><td><span class="badge badge-<?php echo $r['status']=='approved'?'success':'warning'; ?>"><?php echo $r['status']; ?></span></td><td><?php echo $r['received_by_name']; ?></td></tr><?php endforeach; ?></tbody></table></div></div></div></div></body></html>
    <?php
endif;

// =============================================================================
// ALL TRANSFERS PAGE
// =============================================================================
if ($page === 'all_transfers' && getUserRole() === 'company_head'):
    $transfers = db_get_all("SELECT t.*, u1.full_name as issued_by_name FROM material_transfer_to_grinding t LEFT JOIN users u1 ON t.issued_by = u1.id ORDER BY t.transfer_date DESC");
    ?>
    <!DOCTYPE html>
    <html>
    <head><title>All Transfers - ZLN Injera</title><link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css"><style>/* Same styles as all_receiving */</style></head>
    <body><div class="sidebar">...</div><div class="main-content"><div class="header"><h1>🔄 All Material Transfers</h1><div>Welcome, <?php echo $_SESSION['user']['full_name']; ?></div></div><?php display_flash(); ?><div class="card"><div class="card-header">Transfer History</div><div class="card-body"><div class="table-responsive"><table class="table"><thead><tr><th>Date</th><th>Material</th><th>Quantity</th><th>Unit</th><th>Status</th><th>Issued By</th></tr></thead><tbody><?php foreach($transfers as $t): ?><tr><td><?php echo $t['transfer_date']; ?></td><td><?php echo $t['material_name']; ?></td><td><?php echo number_format($t['quantity_transferred'],2); ?></td><td><?php echo $t['unit']; ?></td><td><span class="badge badge-<?php echo $t['status']=='received'?'success':'warning'; ?>"><?php echo $t['status']; ?></span></td><td><?php echo $t['issued_by_name']; ?></td></tr><?php endforeach; ?></tbody></table></div></div></div></div></body></html>
    <?php
endif;

// =============================================================================
// ALL PRODUCTION PAGE
// =============================================================================
if ($page === 'all_production' && getUserRole() === 'company_head'):
    $productions = db_get_all("SELECT b.*, u.full_name as produced_by_name FROM baking_production b JOIN users u ON b.produced_by = u.id ORDER BY b.production_date DESC LIMIT 50");
    ?>
    <!DOCTYPE html>
    <html>
    <head><title>All Production - ZLN Injera</title><link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css"><style>/* Same styles */</style></head>
    <body><div class="sidebar">...</div><div class="main-content"><div class="header"><h1>🏭 All Baking Production</h1><div>Welcome, <?php echo $_SESSION['user']['full_name']; ?></div></div><?php display_flash(); ?><div class="card"><div class="card-header">Production History</div><div class="card-body"><div class="table-responsive"><table class="table"><thead><tr><th>Date</th><th>Shift</th><th>Flour Type</th><th>Flour Used (kg)</th><th>Injera Produced</th><th>Quality</th><th>Produced By</th></tr></thead><tbody><?php foreach($productions as $p): ?><tr><td><?php echo $p['production_date']; ?></td><td><?php echo $p['shift']; ?></td><td><?php echo $p['flour_type']; ?></td><td><?php echo $p['flour_quantity_used']; ?></td><td><?php echo number_format($p['injera_produced']); ?></td><td><span class="badge badge-success"><?php echo $p['quality_rating']; ?></span></td><td><?php echo $p['produced_by_name']; ?></td></tr><?php endforeach; ?></tbody></table></div></div></div></div></body></html>
    <?php
endif;

// =============================================================================
// EXPORT ORDERS PAGE
// =============================================================================
if ($page === 'export_orders' && getUserRole() === 'company_head'):
    $exports = db_get_all("SELECT * FROM export_orders ORDER BY order_date DESC");
    ?>
    <!DOCTYPE html>
    <html>
    <head><title>Export Orders - ZLN Injera</title><link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css"><style>/* Same styles */</style></head>
    <body><div class="sidebar">...</div><div class="main-content"><div class="header"><h1>🚢 Export Orders</h1><div>Welcome, <?php echo $_SESSION['user']['full_name']; ?></div></div><?php display_flash(); ?><div class="card"><div class="card-header">➕ Create New Export Order</div><div class="card-body"><form method="POST"><input type="hidden" name="action" value="create_export"><input type="hidden" name="csrf_token" value="<?php echo csrf_token(); ?>"><div class="form-row"><div class="form-group"><label>Customer Name</label><input type="text" name="customer_name" class="form-control" required></div><div class="form-group"><label>Country</label><input type="text" name="country" class="form-control" required></div></div><div class="form-row"><div class="form-group"><label>Quantity (Cartons)</label><input type="number" name="cartons" class="form-control" required></div><div class="form-group"><label>Shipping Date</label><input type="date" name="shipping_date" class="form-control"></div></div><button type="submit" class="btn btn-success">✅ Create Export Order</button></form></div></div><div class="card"><div class="card-header">Export Order History</div><div class="card-body"><div class="table-responsive"><table class="table"><thead><tr><th>Order Date</th><th>Customer</th><th>Country</th><th>Cartons</th><th>Injera</th><th>Shipping Date</th><th>Status</th></tr></thead><tbody><?php foreach($exports as $e): ?><tr><td><?php echo $e['order_date']; ?></td><td><?php echo htmlspecialchars($e['customer_name']); ?></td><td><?php echo $e['customer_country']; ?></td><td><?php echo $e['quantity_cartons']; ?></td><td><?php echo number_format($e['total_quantity_injera']); ?></td><td><?php echo $e['shipping_date'] ?? '-'; ?></td><td><span class="badge badge-<?php echo $e['status']=='shipped'?'success':'warning'; ?>"><?php echo $e['status']; ?></span></td></tr><?php endforeach; ?></tbody></table></div></div></div></div></body></html>
    <?php
endif;

// =============================================================================
// INVENTORY SUMMARY PAGE
// =============================================================================
if ($page === 'inventory_summary' && getUserRole() === 'company_head'):
    $raw_inventory = db_get_all("SELECT * FROM raw_materials_inventory");
    $flour_inventory = db_get_all("SELECT * FROM flour_inventory");
    ?>
    <!DOCTYPE html>
    <html>
    <head><title>Inventory Summary - ZLN Injera</title><link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css"><style>/* Same styles */</style></head>
    <body><div class="sidebar">...</div><div class="main-content"><div class="header"><h1>📦 Inventory Summary</h1><div>Welcome, <?php echo $_SESSION['user']['full_name']; ?></div></div><?php display_flash(); ?><div class="card"><div class="card-header">Raw Materials Inventory</div><div class="card-body"><div class="table-responsive"><table class="table"><thead><tr><th>Material</th><th>Current Stock</th><th>Unit</th><th>Reorder Level</th><th>Status</th></tr></thead><tbody><?php foreach($raw_inventory as $inv): $low = $inv['current_stock'] <= $inv['reorder_level']; ?><tr><td><?php echo $inv['material_name']; ?></td><td><strong><?php echo number_format($inv['current_stock'],2); ?></strong></td><td><?php echo $inv['unit']; ?></td><td><?php echo $inv['reorder_level']; ?> <?php echo $inv['unit']; ?></td><td><span class="badge badge-<?php echo $low?'danger':'success'; ?>"><?php echo $low?'Low Stock':'Available'; ?></span></td></tr><?php endforeach; ?></tbody></table></div></div></div><div class="card"><div class="card-header">Flour Inventory</div><div class="card-body"><div class="table-responsive"><table class="table"><thead><tr><th>Flour Type</th><th>Current Stock (kg)</th><th>Quality Grade</th></tr></thead><tbody><?php foreach($flour_inventory as $inv): ?><tr><td><?php echo $inv['flour_type']; ?></td><td><strong><?php echo number_format($inv['current_stock'],2); ?></strong> kg</td><td><?php echo $inv['quality_grade']; ?></td></tr><?php endforeach; ?></tbody></table></div></div></div></div></body></html>
    <?php
endif;

// =============================================================================
// LOGIN PAGE
// =============================================================================
if ($page === 'login' || !isLoggedIn()):
?>
<!DOCTYPE html>
<html>
<head>
    <title>ZLN Injera Factory - Production Management System</title>
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body { font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); min-height: 100vh; display: flex; align-items: center; justify-content: center; padding: 20px; }
        .login-container { background: white; padding: 40px; border-radius: 20px; box-shadow: 0 25px 50px rgba(0,0,0,0.3); width: 100%; max-width: 480px; }
        .company-logo { text-align: center; margin-bottom: 30px; }
        .company-logo h1 { color: #2c3e50; font-size: 28px; margin-bottom: 5px; }
        .company-logo h1 i { color: #e74c3c; }
        .subtitle { color: #7f8c8d; font-size: 13px; margin: 3px 0; }
        .form-group { margin-bottom: 22px; }
        label { display: block; margin-bottom: 8px; font-weight: 600; color: #2c3e50; font-size: 14px; }
        input { width: 100%; padding: 12px 15px; border: 2px solid #e0e0e0; border-radius: 10px; font-size: 15px; transition: all 0.3s; }
        input:focus { outline: none; border-color: #667eea; box-shadow: 0 0 0 3px rgba(102,126,234,0.1); }
        .btn { width: 100%; padding: 12px; background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); color: white; border: none; border-radius: 10px; font-size: 16px; font-weight: bold; cursor: pointer; transition: transform 0.3s; }
        .btn:hover { transform: translateY(-2px); }
        .alert { padding: 12px 15px; border-radius: 10px; margin-bottom: 20px; font-size: 14px; }
        .alert-danger { background: #f8d7da; color: #721c24; border: 1px solid #f5c6cb; }
        .role-hint { margin-top: 25px; padding: 15px; background: #f8f9fa; border-radius: 10px; font-size: 12px; }
        .role-hint h4 { margin-bottom: 10px; color: #2c3e50; font-size: 14px; }
        .role-hint p { margin: 5px 0; color: #666; }
        .role-hint strong { color: #3498db; }
    </style>
</head>
<body>
    <div class="login-container">
        <div class="company-logo">
            <h1><i class="fas fa-utensils"></i> ZLN Injera Factory</h1>
            <div class="subtitle">Addis Ababa – Yeka Kifle Ketema</div>
            <div class="subtitle">Export Quality Teff Injera</div>
            <div class="subtitle" style="font-size: 11px; margin-top: 8px;">Production Management System v7.0</div>
        </div>
        <?php if (isset($error)): ?><div class="alert alert-danger"><?php echo htmlspecialchars($error); ?></div><?php endif; ?>
        <?php display_flash(); ?>
        <form method="POST">
            <div class="form-group"><label><i class="fas fa-user"></i> Username</label><input type="text" name="username" placeholder="Enter your username" required autofocus></div>
            <div class="form-group"><label><i class="fas fa-lock"></i> Password</label><input type="password" name="password" placeholder="Enter your password" required></div>
            <button type="submit" name="login" class="btn"><i class="fas fa-sign-in-alt"></i> Login</button>
        </form>
        <div class="role-hint">
            <h4><i class="fas fa-users"></i> Demo Accounts (Password: <strong>password123</strong>):</h4>
            <p><strong>🏢 Company Head:</strong> ceo</p>
            <p><strong>🏭 Production Manager:</strong> production_manager</p>
            <p><strong>📦 Store Keeper:</strong> store_keeper</p>
            <p><strong>🔄 Grinding Manager:</strong> grinding_manager</p>
            <p><strong>🌾 Flour Manager:</strong> flour_manager</p>
            <p><strong>🍞 Baking Manager:</strong> baking_manager</p>
            <p><strong>📦 Packing Manager:</strong> packing_manager</p>
        </div>
    </div>
</body>
</html>
<?php
endif;
?>
