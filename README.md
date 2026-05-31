<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>AssetVerse — Moderator Dashboard</title>
  <!-- Google Fonts: Anuphan (Body) and Kanit (Headers & UI Components) -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Anuphan:wght@300;400;500;600&family=Kanit:wght@300;400;500;600;700&display=swap" rel="stylesheet">
  <!-- FontAwesome Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">

  <style>
    /* ==========================================================================
       1. Core Styling Tokens & Variables (Notion / Linear Minimalist Aesthetic)
       ========================================================================== */
    :root {
      --primary: #2563EB;
      --primary-light: #3B82F6;
      --primary-dark: #1D4ED8;
      
      --approve: #16A34A;
      --approve-hover: #15803D;
      --reject: #DC2626;
      --reject-hover: #B91C1C;
      
      --bg-global: #F8FAFF;
      --card-bg: #FFFFFF;
      --border-color: #E2E8F0;
      
      --text-dark: #0F172A;
      --text-muted: #64748B;
      --text-light: #94A3B8;
      
      --font-display: 'Kanit', sans-serif;
      --font-body: 'Anuphan', sans-serif;
      
      --transition-normal: all 0.25s cubic-bezier(0.4, 0, 0.2, 1);
      
      --shadow-flat: 0 1px 3px rgba(0,0,0,0.05), 0 1px 2px rgba(0,0,0,0.02);
      --shadow-card: 0 4px 6px -1px rgba(0,0,0,0.05), 0 2px 4px -1px rgba(0,0,0,0.02);
      --shadow-hover: 0 10px 15px -3px rgba(37, 99, 235, 0.05), 0 4px 6px -2px rgba(37, 99, 235, 0.02);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      outline: none;
    }

    body {
      font-family: var(--font-body);
      background-color: var(--bg-global);
      color: var(--text-dark);
      overflow-x: hidden;
      line-height: 1.5;
      min-height: 100vh;
    }

    /* Scrollbar Design */
    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-track {
      background: transparent;
    }
    ::-webkit-scrollbar-thumb {
      background: #E2E8F0;
      border-radius: 3px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: var(--text-light);
    }

    /* Input Field Styling */
    .form-control {
      width: 100%;
      padding: 10px 14px;
      border: 1px solid var(--border-color);
      border-radius: 8px;
      font-family: var(--font-body);
      font-size: 0.9rem;
      background: white;
      color: var(--text-dark);
      transition: var(--transition-normal);
    }

    .form-control:focus {
      border-color: var(--primary);
      box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.12);
    }

    /* Button Styling */
    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      padding: 8px 16px;
      border-radius: 8px;
      font-family: var(--font-display);
      font-weight: 600;
      font-size: 0.85rem;
      cursor: pointer;
      border: none;
      transition: var(--transition-normal);
    }

    .btn:active {
      transform: scale(0.98);
    }

    .btn-primary {
      background-color: var(--primary);
      color: white;
    }

    .btn-primary:hover {
      background-color: var(--primary-dark);
    }

    .btn-approve {
      background-color: #DCFCE7;
      color: var(--approve);
      border: 1px solid rgba(22, 163, 74, 0.15);
    }

    .btn-approve:hover {
      background-color: var(--approve);
      color: white;
      box-shadow: 0 4px 10px rgba(22, 163, 74, 0.15);
    }

    .btn-reject {
      background-color: #FEE2E2;
      color: var(--reject);
      border: 1px solid rgba(220, 38, 38, 0.15);
    }

    .btn-reject:hover {
      background-color: var(--reject);
      color: white;
      box-shadow: 0 4px 10px rgba(220, 38, 38, 0.15);
    }

    .btn-secondary {
      background-color: #F1F5F9;
      color: var(--text-muted);
    }

    .btn-secondary:hover {
      background-color: #E2E8F0;
      color: var(--text-dark);
    }

    /* Badge Pill Layout */
    .badge {
      display: inline-flex;
      align-items: center;
      padding: 2px 8px;
      border-radius: 6px;
      font-family: var(--font-display);
      font-weight: 600;
      font-size: 0.75rem;
      letter-spacing: 0.2px;
    }

    .badge-pending {
      background-color: #FEF2F2;
      color: var(--reject);
    }

    .badge-approved {
      background-color: #DCFCE7;
      color: var(--approve);
    }

    .badge-rejected {
      background-color: #F1F5F9;
      color: var(--text-muted);
    }

    /* ==========================================================================
       2. Login View Screen Layout
       ========================================================================== */
    .login-container {
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 24px;
      background: radial-gradient(circle at top right, rgba(37, 99, 235, 0.05) 0%, rgba(248, 250, 255, 1) 70%);
      animation: fadeIn 0.5s ease-out;
    }

    @keyframes fadeIn {
      from { opacity: 0; }
      to { opacity: 1; }
    }

    .login-card {
      background: white;
      border: 1px solid var(--border-color);
      border-radius: 20px;
      padding: 40px;
      width: 100%;
      max-width: 400px;
      box-shadow: var(--shadow-card);
      position: relative;
    }

    .login-logo {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 10px;
      font-family: var(--font-display);
      font-weight: 700;
      font-size: 1.8rem;
      color: var(--primary);
      margin-bottom: 8px;
      text-align: center;
    }

    .login-subtitle {
      font-family: var(--font-body);
      font-size: 0.85rem;
      color: var(--text-muted);
      text-align: center;
      margin-bottom: 32px;
    }

    .login-form-group {
      margin-bottom: 20px;
    }

    .login-label {
      font-family: var(--font-display);
      font-weight: 600;
      font-size: 0.8rem;
      color: var(--text-dark);
      margin-bottom: 6px;
      display: block;
    }

    .login-error {
      background-color: #FFF5F5;
      border: 1px solid #FEB2B2;
      color: #C53030;
      padding: 10px 14px;
      border-radius: 8px;
      font-family: var(--font-body);
      font-size: 0.8rem;
      margin-bottom: 20px;
      display: none;
      align-items: center;
      gap: 8px;
    }

    .login-btn {
      width: 100%;
      padding: 12px;
      font-size: 0.95rem;
      margin-top: 10px;
    }

    .login-lang-container {
      position: absolute;
      top: 16px;
      right: 16px;
    }

    /* ==========================================================================
       3. Main Dashboard Workspace Layout
       ========================================================================== */
    .dashboard-container {
      display: flex;
      min-height: 100vh;
      position: relative; /* Base relative for absolute overlay inside flow */
    }

    /* Sidebar Columns */
    aside {
      width: 240px;
      background: white;
      border-right: 1px solid var(--border-color);
      display: flex;
      flex-direction: column;
      flex-shrink: 0;
      position: sticky;
      top: 0;
      height: 100vh;
    }

    .sidebar-header {
      padding: 24px;
      border-bottom: 1px solid #F1F5F9;
    }

    .sidebar-logo {
      text-decoration: none;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .sidebar-logo-icon {
      background: var(--primary);
      color: white;
      width: 28px;
      height: 28px;
      border-radius: 8px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 0.9rem;
    }

    .sidebar-logo-text {
      font-family: var(--font-display);
      font-weight: 700;
      font-size: 1.25rem;
      color: var(--text-dark);
      letter-spacing: -0.5px;
    }

    .sidebar-logo-badge {
      font-family: var(--font-display);
      font-size: 0.55rem;
      font-weight: 600;
      text-transform: uppercase;
      background: #F1F5F9;
      color: var(--text-muted);
      padding: 1px 6px;
      border-radius: 4px;
      margin-left: 2px;
    }

    .sidebar-menu {
      padding: 20px 12px;
      display: flex;
      flex-direction: column;
      gap: 4px;
      flex-grow: 1;
    }

    .menu-item {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 10px 16px;
      border-radius: 8px;
      font-family: var(--font-display);
      font-weight: 500;
      font-size: 0.9rem;
      color: var(--text-muted);
      cursor: pointer;
      transition: var(--transition-normal);
    }

    .menu-item:hover {
      background-color: #F1F5F9;
      color: var(--text-dark);
    }

    .menu-item.active {
      background-color: #EFF6FF;
      color: var(--primary);
      font-weight: 600;
    }

    .menu-item-left {
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .menu-item-left i {
      font-size: 0.95rem;
      width: 16px;
      text-align: center;
    }

    .sidebar-badge {
      font-size: 0.7rem;
      font-weight: 700;
      padding: 2px 6px;
      border-radius: 10px;
    }

    .sidebar-footer {
      padding: 16px 20px;
      border-top: 1px solid #F1F5F9;
    }

    .btn-logout {
      width: 100%;
      justify-content: flex-start;
      padding: 10px 14px;
      color: #DC2626;
      background-color: transparent;
      border-radius: 8px;
    }

    .btn-logout:hover {
      background-color: #FEF2F2;
    }

    /* Right Main Panel */
    .main-workspace {
      flex-grow: 1;
      display: flex;
      flex-direction: column;
      min-width: 0;
    }

    /* Stats Bar Section */
    .top-stats-strip {
      background-color: white;
      border-bottom: 1px solid var(--border-color);
      padding: 16px 32px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      position: sticky;
      top: 0;
      z-index: 50;
    }

    .stats-cards-wrapper {
      display: flex;
      gap: 24px;
    }

    .stat-mini-card {
      display: flex;
      align-items: center;
      gap: 12px;
      padding-right: 24px;
      border-right: 1px solid #F1F5F9;
    }

    .stat-mini-card:last-child {
      border-right: none;
      padding-right: 0;
    }

    .stat-card-icon {
      width: 32px;
      height: 32px;
      border-radius: 8px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 0.9rem;
    }

    .stat-card-icon.pending {
      background-color: #FFF7ED;
      color: #EA580C;
    }
    .stat-card-icon.approved {
      background-color: #E8F5E9;
      color: var(--approve);
    }
    .stat-card-icon.rejected {
      background-color: #FEF2F2;
      color: var(--reject);
    }

    .stat-card-details {
      display: flex;
      flex-direction: column;
    }

    .stat-val {
      font-family: var(--font-display);
      font-weight: 700;
      font-size: 1.15rem;
      color: var(--text-dark);
      line-height: 1.2;
    }

    .stat-label {
      font-family: var(--font-body);
      font-size: 0.75rem;
      color: var(--text-muted);
    }

    .top-toolbar-right {
      display: flex;
      align-items: center;
      gap: 16px;
    }

    .mod-profile-tag {
      display: flex;
      align-items: center;
      gap: 10px;
      background-color: #F8FAFF;
      border: 1px solid var(--border-color);
      padding: 6px 14px;
      border-radius: 30px;
    }

    .mod-profile-avatar {
      width: 24px;
      height: 24px;
      background-color: var(--primary);
      color: white;
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      font-family: var(--font-display);
      font-weight: 700;
      font-size: 0.75rem;
    }

    .mod-profile-name {
      font-family: var(--font-display);
      font-weight: 600;
      font-size: 0.8rem;
      color: var(--text-dark);
    }

    /* Content Area styling */
    .content-body {
      padding: 32px;
      flex-grow: 1;
      overflow-y: auto;
    }

    .view-title-container {
      margin-bottom: 24px;
    }

    .view-title {
      font-family: var(--font-display);
      font-weight: 700;
      font-size: 1.5rem;
      color: var(--text-dark);
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
    }

    .view-title-left {
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .view-title i {
      color: var(--primary);
    }

    /* Pending Posts Card Grid Layout */
    .posts-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 24px;
    }

    .post-card {
      background: white;
      border: 1px solid var(--border-color);
      border-radius: 12px;
      padding: 20px;
      display: flex;
      flex-direction: column;
      box-shadow: var(--shadow-flat);
      transition: var(--transition-normal);
      animation: cardEnter 0.4s cubic-bezier(0.16, 1, 0.3, 1);
    }

    @keyframes cardEnter {
      from { opacity: 0; transform: translateY(10px); }
      to { opacity: 1; transform: translateY(0); }
    }

    .post-card:hover {
      box-shadow: var(--shadow-card);
      border-color: rgba(37, 99, 235, 0.12);
    }

    .post-header {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      margin-bottom: 14px;
    }

    .post-user-info {
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .user-avatar {
      width: 38px;
      height: 38px;
      border-radius: 50%;
      color: white;
      display: flex;
      align-items: center;
      justify-content: center;
      font-family: var(--font-display);
      font-weight: 700;
      font-size: 0.95rem;
      box-shadow: 0 2px 6px rgba(0,0,0,0.05);
    }

    /* Specific Initial Avatars colors - Question = blue, Showcase = green, Sell = orange */
    .user-avatar.avatar-question { background: linear-gradient(135deg, #2563EB 0%, #1D4ED8 100%); }
    .user-avatar.avatar-showcase { background: linear-gradient(135deg, #16A34A 0%, #15803D 100%); }
    .user-avatar.avatar-sell { background: linear-gradient(135deg, #F97316 0%, #EA580C 100%); }

    .user-meta {
      display: flex;
      flex-direction: column;
    }

    .username {
      font-family: var(--font-display);
      font-weight: 600;
      font-size: 0.9rem;
      color: var(--text-dark);
      line-height: 1.3;
    }

    .posted-time {
      font-family: var(--font-body);
      font-size: 0.75rem;
      color: var(--text-muted);
    }

    .post-header-badges {
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .category-badge {
      padding: 3px 10px;
      font-size: 0.7rem;
      border-radius: 6px;
      font-family: var(--font-display);
      font-weight: 600;
    }

    /* Badges styles - Question = blue, Showcase = green, Sell = orange */
    .category-badge.question { background-color: #EFF6FF; color: #2563EB; border: 1px solid #DBEAFE; }
    .category-badge.showcase { background-color: #ECFDF5; color: #16A34A; border: 1px solid #D1FAE5; }
    .category-badge.sell { background-color: #FFF7ED; color: #EA580C; border: 1px solid #FFEDD5; }

    .post-content {
      font-family: var(--font-body);
      font-size: 0.88rem;
      color: #334155;
      line-height: 1.6;
      margin-bottom: 16px;
      white-space: pre-wrap;
    }

    /* Visual Placeholder boxes based on image count */
    .image-placeholder-container {
      margin-bottom: 16px;
      border-radius: 8px;
      overflow: hidden;
    }

    .post-image-placeholder-full {
      width: 100%;
      aspect-ratio: 16 / 9;
      background: linear-gradient(135deg, #EFF6FF 0%, #F1F5F9 100%);
      border: 1px dashed #93C5FD;
      border-radius: 8px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 6px;
      color: var(--primary);
      font-size: 0.8rem;
      font-family: var(--font-display);
      font-weight: 500;
    }

    .post-image-placeholder-full i {
      font-size: 1.8rem;
    }

    .post-image-placeholder-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
    }

    .post-image-placeholder-half {
      aspect-ratio: 4 / 3;
      background: linear-gradient(135deg, #FFF7ED 0%, #F1F5F9 100%);
      border: 1px dashed #FDBA74;
      border-radius: 8px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 6px;
      color: #EA580C;
      font-size: 0.75rem;
      font-family: var(--font-display);
      font-weight: 500;
      text-align: center;
      padding: 8px;
    }

    .post-image-placeholder-half i {
      font-size: 1.5rem;
    }

    .card-actions {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 12px;
      margin-top: auto;
      border-top: 1px solid #F1F5F9;
      padding-top: 14px;
    }

    /* Assets Grid Layout styles */
    .assets-list-wrapper {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 24px;
    }

    .asset-card {
      background: white;
      border: 1px solid var(--border-color);
      border-radius: 16px;
      overflow: hidden;
      display: flex;
      flex-direction: column;
      box-shadow: var(--shadow-flat);
      transition: var(--transition-normal);
      animation: cardEnter 0.4s cubic-bezier(0.16, 1, 0.3, 1);
    }

    .asset-card:hover {
      box-shadow: var(--shadow-card);
      border-color: rgba(37, 99, 235, 0.12);
    }

    .asset-thumb-preview {
      aspect-ratio: 16 / 9;
      display: flex;
      align-items: center;
      justify-content: center;
      position: relative;
    }

    .asset-thumb-preview.model { background: linear-gradient(135deg, #7F00FF 0%, #E100FF 100%); }
    .asset-thumb-preview.game { background: linear-gradient(135deg, #FF6B6B 0%, #FF8E53 100%); }
    .asset-thumb-preview.web { background: linear-gradient(135deg, #00C6FF 0%, #0072FF 100%); }
    .asset-thumb-preview.audio { background: linear-gradient(135deg, #11998E 0%, #38EF7D 100%); }

    .asset-thumb-preview i {
      font-size: 2.8rem;
      color: white;
      filter: drop-shadow(0 4px 8px rgba(0,0,0,0.15));
    }

    .asset-preview-btn {
      position: absolute;
      bottom: 10px;
      right: 10px;
      background: rgba(15, 23, 42, 0.6);
      backdrop-filter: blur(8px);
      -webkit-backdrop-filter: blur(8px);
      color: white;
      border: none;
      padding: 6px 12px;
      border-radius: 6px;
      font-family: var(--font-display);
      font-size: 0.75rem;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 6px;
      transition: var(--transition-normal);
    }

    .asset-preview-btn:hover {
      background: rgba(15, 23, 42, 0.85);
      transform: translateY(-1px);
    }

    .asset-card-body {
      padding: 16px;
      display: flex;
      flex-direction: column;
      flex-grow: 1;
    }

    .asset-meta-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 6px;
    }

    .asset-type-badge {
      font-family: var(--font-display);
      font-size: 0.75rem;
      font-weight: 600;
      color: var(--text-light);
      text-transform: uppercase;
    }

    .asset-price-tag {
      font-family: var(--font-display);
      font-size: 0.85rem;
      font-weight: 700;
      padding: 1px 8px;
      border-radius: 4px;
    }

    .asset-price-tag.free { background-color: #E8F5E9; color: var(--approve); }
    .asset-price-tag.paid { background-color: #FFF7ED; color: #EA580C; }

    .asset-name {
      font-family: var(--font-display);
      font-weight: 700;
      font-size: 1.05rem;
      color: var(--text-dark);
      margin-bottom: 4px;
    }

    .asset-submitter {
      font-family: var(--font-body);
      font-size: 0.75rem;
      color: var(--text-muted);
      margin-bottom: 12px;
    }

    .asset-desc {
      font-family: var(--font-body);
      font-size: 0.8rem;
      color: var(--text-muted);
      line-height: 1.5;
      margin-bottom: 14px;
    }

    /* History Table view */
    .history-controls {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 16px;
      margin-bottom: 20px;
      background: white;
      border: 1px solid var(--border-color);
      border-radius: 12px;
      padding: 14px 20px;
      box-shadow: var(--shadow-flat);
    }

    .filters-group {
      display: flex;
      align-items: center;
      gap: 16px;
    }

    .filter-selector {
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .filter-selector-label {
      font-family: var(--font-display);
      font-weight: 600;
      font-size: 0.85rem;
      color: var(--text-muted);
    }

    .filter-options-strip {
      display: flex;
      gap: 4px;
      background: #F1F5F9;
      padding: 3px;
      border-radius: 8px;
    }

    .filter-option-btn {
      background: transparent;
      border: none;
      padding: 6px 12px;
      border-radius: 6px;
      font-family: var(--font-body);
      font-weight: 500;
      font-size: 0.8rem;
      color: var(--text-muted);
      cursor: pointer;
      transition: var(--transition-normal);
    }

    .filter-option-btn:hover {
      color: var(--primary);
    }

    .filter-option-btn.active {
      background: white;
      color: var(--primary);
      font-weight: 600;
      box-shadow: 0 2px 4px rgba(0,0,0,0.04);
    }

    .table-container {
      background: white;
      border: 1px solid var(--border-color);
      border-radius: 12px;
      overflow: hidden;
      box-shadow: var(--shadow-flat);
    }

    table {
      width: 100%;
      border-collapse: collapse;
      text-align: left;
    }

    th {
      background-color: #F8FAFF;
      border-bottom: 1px solid var(--border-color);
      padding: 14px 20px;
      font-family: var(--font-display);
      font-weight: 600;
      font-size: 0.85rem;
      color: var(--text-muted);
      text-transform: uppercase;
      letter-spacing: 0.5px;
    }

    td {
      padding: 14px 20px;
      border-bottom: 1px solid #F1F5F9;
      font-family: var(--font-body);
      font-size: 0.85rem;
      color: var(--text-dark);
    }

    tr:last-child td {
      border-bottom: none;
    }

    .table-reason {
      max-width: 200px;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
      color: var(--text-muted);
    }

    .table-footer {
      background-color: #F8FAFF;
      border-top: 1px solid var(--border-color);
      padding: 12px 20px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .table-total-count {
      font-family: var(--font-body);
      font-size: 0.85rem;
      color: var(--text-muted);
      font-weight: 500;
    }

    .btn-export {
      background-color: white;
      border: 1px solid var(--border-color);
      color: var(--text-dark);
      padding: 6px 12px;
      font-size: 0.8rem;
    }

    .btn-export:hover {
      border-color: var(--primary-light);
      color: var(--primary);
    }

    /* Empty state layouts */
    .empty-queue {
      background: white;
      border: 1px dashed var(--border-color);
      border-radius: 16px;
      padding: 64px 24px;
      text-align: center;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      width: 100%;
    }

    .empty-queue-icon {
      font-size: 3rem;
      color: var(--text-light);
      margin-bottom: 14px;
    }

    .empty-queue-title {
      font-family: var(--font-display);
      font-weight: 600;
      font-size: 1.15rem;
      color: var(--text-dark);
      margin-bottom: 4px;
    }

    .empty-queue-desc {
      font-family: var(--font-body);
      font-size: 0.85rem;
      color: var(--text-muted);
    }

    /* ==========================================================================
       4. Rejection Reason Overlay Flow Modal (NO position:fixed!)
       ========================================================================== */
    .dashboard-view-wrapper {
      position: relative; /* Context relative for overlays */
      width: 100%;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
    }

    .modal-overlay {
      position: absolute; /* absolute in-flow overlay */
      inset: 0;
      background: rgba(15, 23, 42, 0.4);
      backdrop-filter: blur(4px);
      -webkit-backdrop-filter: blur(4px);
      display: none; /* Controlled dynamically by JS */
      align-items: center;
      justify-content: center;
      z-index: 1000;
      padding: 24px;
      min-height: 100vh; /* fills view height */
    }

    .modal-overlay.active {
      display: flex;
    }

    .modal-card {
      background: white;
      border: 1px solid var(--border-color);
      border-radius: 16px;
      padding: 28px;
      width: 100%;
      max-width: 460px;
      box-shadow: 0 20px 25px -5px rgba(0,0,0,0.1), 0 10px 10px -5px rgba(0,0,0,0.04);
      transform: scale(0.95);
      transition: var(--transition-normal);
      animation: modalSlide 0.3s cubic-bezier(0.16, 1, 0.3, 1);
    }

    @keyframes modalSlide {
      from { opacity: 0; transform: translateY(12px) scale(0.95); }
      to { opacity: 1; transform: translateY(0) scale(1); }
    }

    .modal-title {
      font-family: var(--font-display);
      font-weight: 700;
      font-size: 1.3rem;
      color: var(--text-dark);
      margin-bottom: 6px;
    }

    .modal-subtitle {
      font-family: var(--font-body);
      font-size: 0.85rem;
      color: var(--text-muted);
      margin-bottom: 20px;
    }

    .modal-subtitle strong {
      color: var(--text-dark);
    }

    .modal-form-group {
      margin-bottom: 16px;
    }

    .modal-label {
      font-family: var(--font-display);
      font-weight: 600;
      font-size: 0.85rem;
      color: var(--text-dark);
      margin-bottom: 6px;
      display: block;
    }

    .modal-select {
      width: 100%;
      padding: 10px 14px;
      border: 1px solid var(--border-color);
      border-radius: 8px;
      font-family: var(--font-body);
      font-size: 0.9rem;
      background: white;
      color: var(--text-dark);
      cursor: pointer;
      margin-bottom: 16px;
    }

    .modal-textarea {
      resize: none;
      min-height: 100px;
      margin-bottom: 24px;
    }

    .modal-actions {
      display: flex;
      justify-content: flex-end;
      gap: 12px;
    }

    /* ==========================================================================
       5. Responsive Layout Styles
       ========================================================================== */
    @media (max-width: 1024px) {
      .posts-grid {
        grid-template-columns: 1fr;
      }
      .assets-list-wrapper {
        grid-template-columns: repeat(2, 1fr);
      }
    }

    @media (max-width: 768px) {
      .dashboard-container {
        flex-direction: column;
      }

      aside {
        width: 100%;
        height: auto;
        position: relative;
        border-right: none;
        border-bottom: 1px solid var(--border-color);
      }

      .sidebar-menu {
        flex-direction: row;
        flex-wrap: wrap;
        padding: 12px;
      }

      .menu-item {
        padding: 6px 12px;
        font-size: 0.8rem;
      }

      .sidebar-footer {
        padding: 8px 12px;
      }

      .top-stats-strip {
        flex-direction: column;
        align-items: flex-start;
        gap: 16px;
        padding: 16px 20px;
      }

      .stats-cards-wrapper {
        width: 100%;
        justify-content: space-between;
      }

      .top-toolbar-right {
        width: 100%;
        justify-content: space-between;
      }

      .content-body {
        padding: 20px;
      }

      .assets-list-wrapper {
        grid-template-columns: 1fr;
      }

      .history-controls {
        flex-direction: column;
        align-items: flex-start;
      }

      .filters-group {
        flex-direction: column;
        align-items: flex-start;
        width: 100%;
      }

      .filter-selector {
        width: 100%;
        justify-content: space-between;
      }
    }
  </style>
</head>
<body>

  <!-- ==========================================================================
       PAGE 1: MODERATOR LOGIN SCREEN
       ========================================================================== -->
  <section class="login-container" id="loginPage">
    <!-- Language Toggle -->
    <div class="login-lang-container">
      <button class="lang-toggle-btn" onclick="toggleLanguage()">
        <i class="fa-solid fa-globe"></i> <span>EN</span>
      </button>
    </div>

    <div class="login-card">
      <div class="login-logo">
        <i class="fa-solid fa-cubes"></i> AssetVerse
      </div>
      <div class="login-subtitle" data-translate="login-subtitle">ระบบตรวจสอบข้อมูลสำหรับผู้ดูแลระบบ</div>
      
      <!-- Display error block -->
      <div class="login-error" id="loginErrorBlock">
        <i class="fa-solid fa-triangle-exclamation"></i>
        <span data-translate="login-error-msg">อีเมลหรือรหัสผ่านไม่ถูกต้อง</span>
      </div>

      <form onsubmit="handleLoginSubmit(event)">
        <div class="login-form-group">
          <label class="login-label" for="loginEmail" data-translate="lbl-email">อีเมลผู้ใช้งาน</label>
          <input type="email" id="loginEmail" class="form-control" placeholder="mod@assetverse.com" required>
        </div>
        <div class="login-form-group">
          <label class="login-label" for="loginPassword" data-translate="lbl-password">รหัสผ่าน</label>
          <input type="password" id="loginPassword" class="form-control" placeholder="••••••••" required>
        </div>
        <button type="submit" class="btn btn-primary login-btn" data-translate="btn-login">เข้าสู่ระบบ</button>
      </form>
    </div>
  </section>

  <!-- ==========================================================================
       PAGE 2: DYNAMIC MODERATOR WORKSPACE
       ========================================================================== -->
  <section class="dashboard-container" id="dashboardPage" style="display: none;">
    <div class="dashboard-view-wrapper">
      
      <!-- FLEX CONTAINER FOR SIDEBAR + MAIN WORKSPACE -->
      <div style="display: flex; flex: 1; width: 100%;">
        
        <!-- LEFT SIDEBAR -->
        <aside>
          <div class="sidebar-header">
            <a href="#" class="sidebar-logo">
              <div class="sidebar-logo-icon"><i class="fa-solid fa-cubes"></i></div>
              <span class="sidebar-logo-text">AssetVerse</span>
            </a>
            <span class="sidebar-logo-badge" data-translate="badge-moderator">ผู้ดูแล / MOD</span>
          </div>
          
          <!-- Navigation Menu -->
          <div class="sidebar-menu">
            <div class="menu-item active" id="menuPosts" onclick="switchView('posts')">
              <div class="menu-item-left">
                <i class="fa-solid fa-clipboard-list"></i>
                <span data-translate="menu-posts">โพสต์รอตรวจ</span>
              </div>
              <span class="badge badge-pending sidebar-badge" id="pendingPostsCount">0</span>
            </div>

            <div class="menu-item" id="menuAssets" onclick="switchView('assets')">
              <div class="menu-item-left">
                <i class="fa-solid fa-cubes-stacked"></i>
                <span data-translate="menu-assets">Asset รอตรวจ</span>
              </div>
              <span class="badge badge-pending sidebar-badge" id="pendingAssetsCount">0</span>
            </div>

            <div class="menu-item" id="menuHistory" onclick="switchView('history')">
              <div class="menu-item-left">
                <i class="fa-solid fa-clock-rotate-left"></i>
                <span data-translate="menu-history">ประวัติการตรวจ</span>
              </div>
            </div>
          </div>

          <div class="sidebar-footer">
            <button class="btn btn-logout" onclick="handleLogout()">
              <i class="fa-solid fa-door-open"></i>
              <span data-translate="btn-logout">ออกจากระบบ</span>
            </button>
          </div>
        </aside>

        <!-- RIGHT CONTENT PANEL -->
        <main class="main-workspace">
          
          <!-- Top Stats Bar Strip -->
          <section class="top-stats-strip">
            <div class="stats-cards-wrapper">
              <div class="stat-mini-card">
                <div class="stat-card-icon pending"><i class="fa-regular fa-clock"></i></div>
                <div class="stat-card-details">
                  <span class="stat-val" id="statPendingTotal">0</span>
                  <span class="stat-label" data-translate="stat-pending">รอตรวจทั้งหมด</span>
                </div>
              </div>
              <div class="stat-mini-card">
                <div class="stat-card-icon approved"><i class="fa-regular fa-circle-check"></i></div>
                <div class="stat-card-details">
                  <span class="stat-val" id="statApproved">0</span>
                  <span class="stat-label" data-translate="stat-approved">อนุมัติแล้ว</span>
                </div>
              </div>
              <div class="stat-mini-card">
                <div class="stat-card-icon rejected"><i class="fa-regular fa-circle-xmark"></i></div>
                <div class="stat-card-details">
                  <span class="stat-val" id="statRejected">0</span>
                  <span class="stat-label" data-translate="stat-rejected">ปฏิเสธแล้ว</span>
                </div>
              </div>
            </div>

            <div class="top-toolbar-right">
              <!-- Language Toggle -->
              <button class="lang-toggle-btn" onclick="toggleLanguage()">
                <i class="fa-solid fa-globe"></i> <span>EN</span>
              </button>
              
              <!-- Profile Badge Tag -->
              <div class="mod-profile-tag">
                <div class="mod-profile-avatar">M</div>
                <span class="mod-profile-name">Mod-01</span>
              </div>
            </div>
          </section>

          <!-- Central View Content Area -->
          <section class="content-body">
            
            <!-- DYNAMIC VIEWS WRAPPER -->
            <div id="activeViewContainer">
              <!-- JS will render active panel dynamically here -->
            </div>

          </section>

        </main>
      </div>

      <!-- ==========================================================================
           REJECTION REASON MODAL (In-Flow Absolute Overlay - Satisfies NO position:fixed requirement!)
           ========================================================================== -->
      <div class="modal-overlay" id="rejectModal">
        <div class="modal-card">
          <h4 class="modal-title" data-translate="modal-reject-title">ระบุเหตุผลที่ปฏิเสธ</h4>
          <p class="modal-subtitle"><span data-translate="modal-rejecting-item">กำลังปฏิเสธ:</span> <strong id="rejectModalItemName">-</strong></p>
          
          <form onsubmit="submitRejection(event)">
            
            <div class="modal-form-group">
              <label class="modal-label" data-translate="modal-lbl-reason">เลือกเหตุผลที่ต้องการปฏิเสธ</label>
              <select id="rejectionReasonSelect" class="modal-select" onchange="handleRejectionReasonChange()" required>
                <option value="" disabled selected data-translate="opt-placeholder">-- กรุณาเลือกเหตุผล --</option>
                <option value="เนื้อหาไม่เหมาะสม" data-translate="opt-reason-1">เนื้อหาไม่เหมาะสม</option>
                <option value="ไฟล์ไม่ครบหรือเสียหาย" data-translate="opt-reason-2">ไฟล์ไม่ครบหรือเสียหาย</option>
                <option value="ราคาไม่สมเหตุสมผล" data-translate="opt-reason-3">ราคาไม่สมเหตุสมผล</option>
                <option value="รูปภาพ/Preview ไม่ชัดเจน" data-translate="opt-reason-4">รูปภาพ/Preview ไม่ชัดเจน</option>
                <option value="อื่นๆ" data-translate="opt-reason-5">อื่นๆ (ระบุเอง)</option>
              </select>
            </div>

            <div class="modal-form-group">
              <label class="modal-label" id="modalTextareaLabel" data-translate="modal-lbl-details">รายละเอียดเพิ่มเติม</label>
              <textarea id="rejectionReasonInput" class="form-control modal-textarea" placeholder="ระบุข้อมูลรายละเอียดเพิ่มเติม..." oninput="handleRejectionTextareaInput()"></textarea>
            </div>

            <div class="modal-actions">
              <button type="button" class="btn btn-secondary" onclick="closeRejectModal()" data-translate="btn-cancel">ยกเลิก</button>
              <button type="submit" id="btnConfirmReject" class="btn btn-reject" disabled data-translate="btn-confirm-reject">ยืนยันปฏิเสธ</button>
            </div>

          </form>
        </div>
      </div>

    </div>
  </section>

  <!-- ==========================================================================
       Vanilla JavaScript Logic & State Storage
       ========================================================================== -->
  <script>
    /* ==========================================================================
       A. Core Mock Datasets
       ========================================================================== */
    
    // 1. Pending Posts Queue (Exactly 4 items matching precise spec keys: type, authorName, authorInitials, createdAt, content, images, price)
    let pendingPosts = [
      {
        id: "post_1",
        type: "showcase", // question | showcase | sell
        authorName: "Somchai L.",
        authorInitials: "SL",
        createdAt: "5 mins ago",
        createdAtTh: "5 นาทีที่แล้ว",
        contentTh: "ขออวดงานชิ้นใหม่ครับ เป็นโมเดลพระนเรศวรมหาราช 3D รายละเอียดเยอะมาก ใช้ ZBrush ปั้นและลงสีใน Substance Painter ทุกคนคิดว่าสัดส่วนกับพื้นผิวเป็นอย่างไรบ้างครับ ติชมได้เลย!",
        contentEn: "Requesting feedback on my new 3D model of King Naresuan. Hand-sculpted in ZBrush and textured in Substance Painter. How are the anatomical proportions and high-poly textures looking?",
        images: ["KingNaresuan_Render.png"], // 1 image -> full-width placeholder box
        price: null
      },
      {
        id: "post_2",
        type: "question", // question | showcase | sell
        authorName: "Nattawut P.",
        authorInitials: "NP",
        createdAt: "20 mins ago",
        createdAtTh: "20 นาทีที่แล้ว",
        contentTh: "ช่วยด้วยครับ! นำเข้าโมเดล FBX เข้ามาใน Unity แล้วแสงสะท้อนมันดูเยิ้มแปลก ๆ เหมือนลูกบอลพลาสติก ทั้งที่ตั้งค่า Material เป็น Metallic 0.8 และ Smoothness 0.9 ใน Blender แล้ว ต้องแก้ที่ Shader หรือเปล่าครับ?",
        contentEn: "Need assistance! When importing FBX models into Unity, specular reflections look unnaturally glossy like a plastic toy. Even though Metallic is 0.8 and Smoothness is 0.9 in Blender, how do I configure standard shaders?",
        images: [], // 0 images -> no placeholder box
        price: null
      },
      {
        id: "post_3",
        type: "sell", // question | showcase | sell
        authorName: "Waranya K.",
        authorInitials: "WK",
        createdAt: "1 hour ago",
        createdAtTh: "1 ชั่วโมงที่แล้ว",
        contentTh: "เปิดขายแล้วค่ะ! แพ็กเทมเพลตเว็บ Portfolio สไตล์ Notion สะอาด สบายตา จัดวางโค้ดเป็นระเบียบสุด ๆ เหมาะกับนักพัฒนาเว็บบอร์ดหรือน้อง ๆ ที่เตรียมฝึกงาน ราคาเป็นกันเอง สนใจติดต่อหลังไมค์ได้เลย",
        contentEn: "Now Available! Notion-style portfolio web template pack. Minimalist grids, clean vanilla HTML/CSS layout, and highly readable directories. Perfect for web developers and interns.",
        images: ["Notion_UI_Preview_1.png", "Notion_UI_Preview_2.png"], // 2 images -> 2-column grid placeholders
        price: 150
      },
      {
        id: "post_4",
        type: "showcase", // question | showcase | sell
        authorName: "Anya T.",
        authorInitials: "AT",
        createdAt: "2 hours ago",
        createdAtTh: "2 ชั่วโมงที่แล้ว",
        contentTh: "ทดสอบบันทึกเสียงฝนตกฟ้าร้องในสวนหลังบ้านเพื่อนำไปใช้ประกอบโปรเจกต์ส่วนตัว เอาซาวด์แทร็กสั้น ๆ มาแบ่งปันเผื่อเพื่อน ๆ เอาไปประกอบฉากวาดการ์ตูนหรือสร้างเกมเล็ก ๆ นะคะ",
        contentEn: "Tested high-fidelity storm and rain ambient recordings in my backyard. Sharing this atmospheric sound clip for game designers or animators in need of nature soundscapes.",
        images: [], // 0 images -> no placeholder box
        price: null
      }
    ];

    // 2. Pending Assets Queue (Exactly 3 items)
    let pendingAssets = [
      {
        id: "asset_1",
        name_th: "ดาบโบราณลงอักขระ 3D",
        name_en: "Sacred Runes Ancient Sword",
        category: "3d",
        submitter: "SiamBlade",
        date: "30/05/2026",
        price: 290,
        desc_th: "โมเดลดาบโบราณความละเอียดสูง มีลวดลายขัดอักขระขอมโบราณเรืองแสง พร้อมตั้งค่า PBR Material สำเร็จรูปใน Unity",
        desc_en: "High-detail historical sword with glowing sacred runes, pre-configured PBR materials for Unity."
      },
      {
        id: "asset_2",
        name_th: "คลังเพลงประกอบแนวสยองขวัญ",
        name_en: "Horror Ambient Music Pack",
        category: "audio",
        submitter: "MelodyDark",
        date: "30/05/2026",
        price: 0,
        desc_th: "ชุดเพลงบรรยากาศสุดหลอนและเสียงประกอบฉากตกใจ 15 แทร็ก ในฟอร์แมต WAV บันทึกเสียงความละเอียดสูง ไร้เสียงรบกวน",
        desc_en: "15 tracks of cinematic haunting background scores and jump-scare sound effects in high-resolution WAV format."
      },
      {
        id: "asset_3",
        name_th: "เทมเพลตแดชบอร์ดสไตล์ Notion",
        name_en: "Notion Style Workspace Template",
        category: "web",
        submitter: "NotionBuilder",
        date: "29/05/2026",
        price: 120,
        desc_th: "หน้าเว็บบอร์ดแดชบอร์ดสุดคลีน คล้ายหน้าต่าง Notion เหมาะสำหรับเขียนโครงงานส่วนตัวหรือบริหารจัดการคิวส่งของร้านค้า",
        desc_en: "Ultra-clean Notion-inspired dashboard page, perfect for project management or e-commerce tracking panels."
      }
    ];

    // 3. Reviewed Audit History Data Store (6 pre-populated logs matching exactly the specifications)
    let auditHistory = [
      {
        id: "audit_1",
        itemType: "โพสต์",
        itemTypeEn: "Post",
        itemTitle: "สอบถามการขึ้นโมเดลเกลียว",
        authorName: "Krit Studio",
        action: "approved",
        reason: "-",
        reviewedAt: "30/05/2026 14:20",
        reviewedBy: "Mod-01"
      },
      {
        id: "audit_2",
        itemType: "Asset",
        itemTypeEn: "Asset",
        itemTitle: "Sci-Fi Laser Gun Model",
        authorName: "CyberMech",
        action: "rejected",
        reason: "รูปภาพ/Preview ไม่ชัดเจน",
        reviewedAt: "30/05/2026 13:15",
        reviewedBy: "Mod-01"
      },
      {
        id: "audit_3",
        itemType: "โพสต์",
        itemTypeEn: "Post",
        itemTitle: "แจกโมเดลรถแข่งซุปเปอร์คาร์",
        authorName: "SpeedRunner",
        action: "approved",
        reason: "-",
        reviewedAt: "30/05/2026 11:30",
        reviewedBy: "Mod-02"
      },
      {
        id: "audit_4",
        itemType: "Asset",
        itemTypeEn: "Asset",
        itemTitle: "Medieval Castle Pack",
        authorName: "ArchLover",
        action: "approved",
        reason: "-",
        reviewedAt: "30/05/2026 09:45",
        reviewedBy: "Mod-01"
      },
      {
        id: "audit_5",
        itemType: "โพสต์",
        itemTypeEn: "Post",
        itemTitle: "โปรโมทช่องการสอนปั้นโมเดลสไตล์การ์ตูน",
        authorName: "ToonCraft",
        action: "approved",
        reason: "-",
        reviewedAt: "29/05/2026 18:20",
        reviewedBy: "Mod-02"
      },
      {
        id: "audit_6",
        itemType: "Asset",
        itemTypeEn: "Asset",
        itemTitle: "ชุดโมเดลสยองขวัญ Zombie",
        authorName: "DarkArt",
        action: "rejected",
        reason: "เนื้อหาไม่เหมาะสม",
        reviewedAt: "29/05/2026 16:10",
        reviewedBy: "Mod-01"
      }
    ];

    // Global Stats Counter States
    let stats = {
      approved: 4,  // matched with 4 approved items in pre-populated logs
      rejected: 2   // matched with 2 rejected items in pre-populated logs
    };

    // Active Interface States
    let currentView = "posts"; // posts, assets, history
    let currentLang = "th"; // default is Thai
    
    // Combined History Filter State variables
    let filterStatus = "all"; // all, approved, rejected
    let filterType = "all";   // all, post, asset

    let rejectTarget = null; // Store reference of item currently being reviewed for rejection

    /* ==========================================================================
       B. Bilingual Dictionary & Localization Logic
       ========================================================================== */
    const translations = {
      th: {
        "login-subtitle": "ระบบตรวจสอบข้อมูลสำหรับผู้ดูแลระบบ",
        "login-error-msg": "อีเมลหรือรหัสผ่านไม่ถูกต้อง",
        "lbl-email": "อีเมลผู้ใช้งาน",
        "lbl-password": "รหัสผ่าน",
        "btn-login": "เข้าสู่ระบบ",
        "badge-moderator": "ผู้ดูแล / MOD",
        "menu-posts": "โพสต์รอตรวจ",
        "menu-assets": "Asset รอตรวจ",
        "menu-history": "ประวัติการตรวจ",
        "btn-logout": "ออกจากระบบ",
        "stat-pending": "รอตรวจทั้งหมด",
        "stat-approved": "อนุมัติแล้ว",
        "stat-rejected": "ปฏิเสธแล้ว",
        "modal-reject-title": "ระบุเหตุผลที่ปฏิเสธ",
        "modal-rejecting-item": "กำลังปฏิเสธ:",
        "modal-lbl-reason": "เลือกเหตุผลที่ต้องการปฏิเสธ",
        "modal-lbl-details": "รายละเอียดเพิ่มเติม",
        "opt-placeholder": "-- กรุณาเลือกเหตุผล --",
        "opt-reason-1": "เนื้อหาไม่เหมาะสม",
        "opt-reason-2": "ไฟล์ไม่ครบหรือเสียหาย",
        "opt-reason-3": "ราคาไม่สมเหตุสมผล",
        "opt-reason-4": "รูปภาพ/Preview ไม่ชัดเจน",
        "opt-reason-5": "อื่นๆ (ระบุเอง)",
        "btn-cancel": "ยกเลิก",
        "btn-confirm-reject": "ยืนยันปฏิเสธ",
        "posts-view-title": "โพสต์ที่รอการตรวจสอบ",
        "assets-view-title": "Asset ที่รอการตรวจสอบ",
        "history-view-title": "ประวัติการตรวจสอบทั้งหมด",
        "btn-approve": "✓ อนุมัติ",
        "btn-reject": "✗ ปฏิเสธ",
        "btn-preview": "ดู Preview",
        "badge-cat-question": "❓ ถามตอบ",
        "badge-cat-showcase": "🎨 โชว์งาน",
        "badge-cat-sell": "🏷️ ขายงาน",
        "asset-type-3d": "3D Model",
        "asset-type-audio": "งานเสียง",
        "asset-type-web": "เว็บ",
        "price-free": "ฟรี",
        "empty-posts": "✅ ไม่มีโพสต์รอตรวจแล้ว",
        "empty-posts-desc": "ผู้ดูแลระบบตรวจสอบโพสต์คอมมูนิตี้ครบถ้วนแล้ว",
        "empty-assets": "ไม่มี Asset ค้างในคิว",
        "empty-assets-desc": "ผู้ขายทั้งหมดได้รับการตรวจข้อมูลเรียบร้อยแล้ว",
        "empty-history": "ไม่พบรายการที่ตรงกัน",
        "empty-history-desc": "กรุณาปรับปรุงตัวเลือกตัวกรองของคุณ",
        "th-type": "ประเภท",
        "th-name": "ชื่อโพสต์ / Asset",
        "th-author": "ผู้ส่ง",
        "th-result": "ผลลัพธ์",
        "th-reason": "เหตุผล",
        "th-time": "วันที่",
        "result-approved": "✓ อนุมัติ",
        "result-rejected": "✗ ปฏิเสธ",
        "filter-lbl-status": "สถานะ:",
        "filter-lbl-type": "ประเภท:",
        "filter-all": "ทั้งหมด",
        "filter-approved": "อนุมัติแล้ว",
        "filter-rejected": "ปฏิเสธแล้ว",
        "filter-post": "โพสต์",
        "filter-asset": "Asset",
        "btn-export": "ส่งออก CSV",
        "txt-showing": "แสดง",
        "txt-items": "รายการ"
      },
      en: {
        "login-subtitle": "Quality Assurance System for Moderators",
        "login-error-msg": "Invalid email or password.",
        "lbl-email": "Email Address",
        "lbl-password": "Password",
        "btn-login": "Access Account",
        "badge-moderator": "Moderator / MOD",
        "menu-posts": "Pending Posts",
        "menu-assets": "Pending Assets",
        "menu-history": "Audit History",
        "btn-logout": "Sign Out",
        "stat-pending": "Total Pending",
        "stat-approved": "Approved Items",
        "stat-rejected": "Rejected Items",
        "modal-reject-title": "Rejection Specifications",
        "modal-rejecting-item": "Rejecting:",
        "modal-lbl-reason": "Select a Rejection Reason",
        "modal-lbl-details": "Additional Details",
        "opt-placeholder": "-- Please select a reason --",
        "opt-reason-1": "Inappropriate Content",
        "opt-reason-2": "Incomplete or Damaged Files",
        "opt-reason-3": "Unreasonable Pricing Structure",
        "opt-reason-4": "Blurry Preview / Missing Image",
        "opt-reason-5": "Other (Specify below)",
        "btn-cancel": "Cancel",
        "btn-confirm-reject": "Confirm Reject",
        "posts-view-title": "Community Posts Pending Review",
        "assets-view-title": "Marketplace Assets Pending Review",
        "history-view-title": "AssetVerse Audit Trail History",
        "btn-approve": "✓ Approve",
        "btn-reject": "✗ Reject",
        "btn-preview": "View Preview",
        "badge-cat-question": "❓ Q&A",
        "badge-cat-showcase": "🎨 Showcase",
        "badge-cat-sell": "🏷️ Selling",
        "asset-type-3d": "3D Model",
        "asset-type-audio": "Audio Pack",
        "asset-type-web": "Web Design",
        "price-free": "FREE",
        "empty-posts": "✅ No posts waiting in queue",
        "empty-posts-desc": "Great job! All community articles are verified.",
        "empty-assets": "No assets waiting in queue",
        "empty-assets-desc": "All publisher items have been reviewed.",
        "empty-history": "No matching audits found",
        "empty-history-desc": "Try resetting or adjusting your combined filter tags.",
        "th-type": "Type",
        "th-name": "Item / Post Title",
        "th-author": "Author / Submitter",
        "th-result": "Verdict",
        "th-reason": "Reason / Remark",
        "th-time": "Date Time",
        "result-approved": "✓ Approved",
        "result-rejected": "✗ Rejected",
        "filter-lbl-status": "Status:",
        "filter-lbl-type": "Type:",
        "filter-all": "All",
        "filter-approved": "Approved",
        "filter-rejected": "Rejected",
        "filter-post": "Posts",
        "filter-asset": "Assets",
        "btn-export": "Export CSV",
        "txt-showing": "Showing",
        "txt-items": "items"
      }
    };

    /* ==========================================================================
       C. Core Authentication Functions
       ========================================================================== */
    function handleLoginSubmit(e) {
      e.preventDefault();
      
      const email = document.getElementById("loginEmail").value.trim();
      const pass = document.getElementById("loginPassword").value.trim();
      const errBlock = document.getElementById("loginErrorBlock");

      if (email === "mod@assetverse.com" && pass === "mod1234") {
        errBlock.style.display = "none";
        document.getElementById("loginPage").style.display = "none";
        document.getElementById("dashboardPage").style.display = "flex";
        
        updateStatsCounters();
        renderActiveView();
      } else {
        errBlock.style.display = "flex";
      }
    }

    function handleLogout() {
      document.getElementById("loginEmail").value = "";
      document.getElementById("loginPassword").value = "";
      document.getElementById("loginErrorBlock").style.display = "none";
      
      document.getElementById("dashboardPage").style.display = "none";
      document.getElementById("loginPage").style.display = "flex";
    }

    /* ==========================================================================
       D. UI & Rendering Engine Layout Operations
       ========================================================================== */

    function switchView(viewName) {
      currentView = viewName;
      
      const menus = ["Posts", "Assets", "History"];
      menus.forEach(m => {
        document.getElementById(`menu${m}`).classList.remove("active");
      });
      
      const targetId = "menu" + viewName.charAt(0).toUpperCase() + viewName.slice(1);
      const targetMenu = document.getElementById(targetId);
      if (targetMenu) targetMenu.classList.add("active");

      renderActiveView();
    }

    function renderActiveView() {
      const container = document.getElementById("activeViewContainer");
      container.innerHTML = ""; 

      if (currentView === "posts") {
        renderPendingPostsView(container);
      } else if (currentView === "assets") {
        renderPendingAssetsView(container);
      } else if (currentView === "history") {
        renderAuditHistoryView(container);
      }
    }

    function updateStatsCounters() {
      const pendingTotal = pendingPosts.length + pendingAssets.length;
      
      document.getElementById("statPendingTotal").textContent = pendingTotal;
      document.getElementById("statApproved").textContent = stats.approved;
      document.getElementById("statRejected").textContent = stats.rejected;

      document.getElementById("pendingPostsCount").textContent = pendingPosts.length;
      document.getElementById("pendingAssetsCount").textContent = pendingAssets.length;

      document.getElementById("pendingPostsCount").style.display = (pendingPosts.length === 0) ? "none" : "inline-flex";
      document.getElementById("pendingAssetsCount").style.display = (pendingAssets.length === 0) ? "none" : "inline-flex";
    }

    // A. Render Pending Posts View
    function renderPendingPostsView(container) {
      const titleWrapper = document.createElement("div");
      titleWrapper.className = "view-title-container";
      titleWrapper.innerHTML = `
        <h2 class="view-title">
          <span class="view-title-left">
            <i class="fa-solid fa-clipboard-list"></i>
            <span data-translate="posts-view-title">${translations[currentLang]["posts-view-title"]}</span>
          </span>
        </h2>
      `;
      container.appendChild(titleWrapper);

      if (pendingPosts.length === 0) {
        const empty = document.createElement("div");
        empty.className = "empty-queue";
        empty.innerHTML = `
          <div class="empty-queue-icon" style="color: #16A34A;"><i class="fa-regular fa-circle-check"></i></div>
          <div class="empty-queue-title" data-translate="empty-posts" style="font-weight: 700; color: #16A34A;">${translations[currentLang]["empty-posts"]}</div>
          <div class="empty-queue-desc" data-translate="empty-posts-desc">${translations[currentLang]["empty-posts-desc"]}</div>
        `;
        container.appendChild(empty);
        return;
      }

      const grid = document.createElement("div");
      grid.className = "posts-grid";

      pendingPosts.forEach(post => {
        const time = (currentLang === "th") ? post.createdAtTh : post.createdAt;
        const content = (currentLang === "th") ? post.contentTh : post.contentEn;
        const catLabel = translations[currentLang][`badge-cat-${post.type}`];
        
        const card = document.createElement("div");
        card.className = "post-card";
        card.setAttribute("id", post.id);

        // Specific avatar type styling class
        let avatarClass = "avatar-question";
        if (post.type === "showcase") avatarClass = "avatar-showcase";
        if (post.type === "sell") avatarClass = "avatar-sell";

        // Price badge display for sell posts (displays orange badge)
        let priceBadge = "";
        if (post.type === "sell" && post.price) {
          priceBadge = `<span class="badge category-badge sell" style="margin-right: 4px; font-weight: 700;">฿${post.price}</span>`;
        }

        // Beautiful visual image placeholder box based on single or double grid representation
        let imgHTML = "";
        if (post.images && post.images.length > 0) {
          if (post.images.length === 1) {
            imgHTML = `
              <div class="image-placeholder-container">
                <div class="post-image-placeholder-full">
                  <i class="fa-regular fa-image"></i>
                  <span>🖼️ Preview: ${post.images[0]}</span>
                </div>
              </div>
            `;
          } else if (post.images.length >= 2) {
            imgHTML = `
              <div class="image-placeholder-container">
                <div class="post-image-placeholder-grid">
                  <div class="post-image-placeholder-half">
                    <i class="fa-regular fa-images"></i>
                    <span>🖼️ Preview: ${post.images[0]}</span>
                  </div>
                  <div class="post-image-placeholder-half">
                    <i class="fa-regular fa-images"></i>
                    <span>🖼️ Preview: ${post.images[1]}</span>
                  </div>
                </div>
              </div>
            `;
          }
        }

        card.innerHTML = `
          <div class="post-header">
            <div class="post-user-info">
              <div class="user-avatar ${avatarClass}">${post.authorInitials}</div>
              <div class="user-meta">
                <span class="username" style="font-weight: 500;">${post.authorName}</span>
                <span class="posted-time">${time}</span>
              </div>
            </div>
            <div class="post-header-badges">
              ${priceBadge}
              <span class="badge category-badge ${post.type}">${catLabel}</span>
            </div>
          </div>
          
          <p class="post-content">${content}</p>
          
          ${imgHTML}

          <div class="card-actions">
            <button class="btn btn-reject" onclick="triggerRejectItem('${post.id}', 'post')">
              <i class="fa-solid fa-xmark"></i> <span data-translate="btn-reject">${translations[currentLang]["btn-reject"]}</span>
            </button>
            <button class="btn btn-approve" onclick="approveItem('${post.id}', 'post')">
              <i class="fa-solid fa-check"></i> <span data-translate="btn-approve">${translations[currentLang]["btn-approve"]}</span>
            </button>
          </div>
        `;
        grid.appendChild(card);
      });

      container.appendChild(grid);
    }

    // B. Render Pending Assets View
    function renderPendingAssetsView(container) {
      const titleWrapper = document.createElement("div");
      titleWrapper.className = "view-title-container";
      titleWrapper.innerHTML = `
        <h2 class="view-title">
          <span class="view-title-left">
            <i class="fa-solid fa-cubes-stacked"></i>
            <span data-translate="assets-view-title">${translations[currentLang]["assets-view-title"]}</span>
          </span>
        </h2>
      `;
      container.appendChild(titleWrapper);

      if (pendingAssets.length === 0) {
        const empty = document.createElement("div");
        empty.className = "empty-queue";
        empty.innerHTML = `
          <div class="empty-queue-icon" style="color: #16A34A;"><i class="fa-regular fa-circle-check"></i></div>
          <div class="empty-queue-title" data-translate="empty-assets" style="font-weight: 700; color: #16A34A;">${translations[currentLang]["empty-assets"]}</div>
          <div class="empty-queue-desc" data-translate="empty-assets-desc">${translations[currentLang]["empty-assets-desc"]}</div>
        `;
        container.appendChild(empty);
        return;
      }

      const grid = document.createElement("div");
      grid.className = "assets-list-wrapper";

      pendingAssets.forEach(asset => {
        const name = (currentLang === "th") ? asset.name_th : asset.name_en;
        const desc = (currentLang === "th") ? asset.desc_th : asset.desc_en;
        const typeLabel = translations[currentLang][`asset-type-${asset.category}`] || asset.category.toUpperCase();

        const isFree = asset.price === 0;
        const priceText = isFree ? translations[currentLang]["price-free"] : `฿${asset.price}`;
        const priceClass = isFree ? "free" : "paid";

        const card = document.createElement("div");
        card.className = "asset-card";
        card.setAttribute("id", asset.id);

        card.innerHTML = `
          <div class="asset-thumb-preview ${asset.category}">
            <i class="fa-solid ${getCategoryIcon(asset.category)}"></i>
            <button class="asset-preview-btn" onclick="previewAsset('${name}')">
              <i class="fa-regular fa-eye"></i>
              <span data-translate="btn-preview">${translations[currentLang]["btn-preview"]}</span>
            </button>
          </div>
          
          <div class="asset-card-body">
            <div class="asset-meta-header">
              <span class="asset-type-badge">${typeLabel}</span>
              <span class="asset-price-tag ${priceClass}">${priceText}</span>
            </div>
            <h4 class="asset-name">${name}</h4>
            <div class="asset-submitter">By: <strong>${asset.submitter}</strong> | ${asset.date}</div>
            <p class="asset-desc">${desc}</p>
            
            <div class="card-actions">
              <button class="btn btn-reject" onclick="triggerRejectItem('${asset.id}', 'asset')">
                <i class="fa-solid fa-xmark"></i> <span data-translate="btn-reject">${translations[currentLang]["btn-reject"]}</span>
              </button>
              <button class="btn btn-approve" onclick="approveItem('${asset.id}', 'asset')">
                <i class="fa-solid fa-check"></i> <span data-translate="btn-approve">${translations[currentLang]["btn-approve"]}</span>
              </button>
            </div>
          </div>
        `;
        grid.appendChild(card);
      });

      container.appendChild(grid);
    }

    // C. Render Reviewed Audit History view with Combined Interactive JS Filters
    function renderAuditHistoryView(container) {
      const titleWrapper = document.createElement("div");
      titleWrapper.className = "view-title-container";
      titleWrapper.innerHTML = `
        <h2 class="view-title">
          <span class="view-title-left">
            <i class="fa-solid fa-clock-rotate-left"></i>
            <span data-translate="history-view-title">${translations[currentLang]["history-view-title"]}</span>
          </span>
        </h2>
      `;
      container.appendChild(titleWrapper);

      // Render Filters Strip layout (Status tags & Type tags combined!)
      const filterStrip = document.createElement("div");
      filterStrip.className = "history-controls";
      filterStrip.innerHTML = `
        <div class="filters-group">
          <!-- Status combined filter tag group -->
          <div class="filter-selector">
            <span class="filter-selector-label" data-translate="filter-lbl-status">${translations[currentLang]["filter-lbl-status"]}</span>
            <div class="filter-options-strip">
              <button class="filter-option-btn ${filterStatus === 'all' ? 'active' : ''}" onclick="applyHistoryFilter('status', 'all')" data-translate="filter-all">${translations[currentLang]["filter-all"]}</button>
              <button class="filter-option-btn ${filterStatus === 'approved' ? 'active' : ''}" onclick="applyHistoryFilter('status', 'approved')" data-translate="filter-approved">${translations[currentLang]["filter-approved"]}</button>
              <button class="filter-option-btn ${filterStatus === 'rejected' ? 'active' : ''}" onclick="applyHistoryFilter('status', 'rejected')" data-translate="filter-rejected">${translations[currentLang]["filter-rejected"]}</button>
            </div>
          </div>
          <!-- Type combined filter tag group -->
          <div class="filter-selector">
            <span class="filter-selector-label" data-translate="filter-lbl-type">${translations[currentLang]["filter-lbl-type"]}</span>
            <div class="filter-options-strip">
              <button class="filter-option-btn ${filterType === 'all' ? 'active' : ''}" onclick="applyHistoryFilter('type', 'all')" data-translate="filter-all">${translations[currentLang]["filter-all"]}</button>
              <button class="filter-option-btn ${filterType === 'post' ? 'active' : ''}" onclick="applyHistoryFilter('type', 'post')" data-translate="filter-post">${translations[currentLang]["filter-post"]}</button>
              <button class="filter-option-btn ${filterType === 'asset' ? 'active' : ''}" onclick="applyHistoryFilter('type', 'asset')" data-translate="filter-asset">${translations[currentLang]["filter-asset"]}</button>
            </div>
          </div>
        </div>
      `;
      container.appendChild(filterStrip);

      // Perform Combined JS Filtering on data array
      const filteredLogs = auditHistory.filter(log => {
        // Status filter matching check
        const matchStatus = (filterStatus === "all") || (log.action === filterStatus);
        
        // Type filter matching check
        let isPost = (log.itemType === "โพสต์" || log.itemTypeEn === "Post");
        let isAsset = (log.itemType === "Asset" || log.itemTypeEn === "Asset");
        const matchType = (filterType === "all") || 
                          (filterType === "post" && isPost) || 
                          (filterType === "asset" && isAsset);
        
        return matchStatus && matchType;
      });

      if (filteredLogs.length === 0) {
        const empty = document.createElement("div");
        empty.className = "empty-queue";
        empty.innerHTML = `
          <div class="empty-queue-icon"><i class="fa-solid fa-filter-circle-xmark"></i></div>
          <div class="empty-queue-title" data-translate="empty-history">${translations[currentLang]["empty-history"]}</div>
          <div class="empty-queue-desc" data-translate="empty-history-desc">${translations[currentLang]["empty-history-desc"]}</div>
        `;
        container.appendChild(empty);
        return;
      }

      const tableWrapper = document.createElement("div");
      tableWrapper.className = "table-container";

      let rowsHTML = "";
      filteredLogs.forEach(entry => {
        const resultText = (entry.action === "approved") 
          ? translations[currentLang]["result-approved"]
          : translations[currentLang]["result-rejected"];
        const badgeClass = (entry.action === "approved") ? "badge-approved" : "badge-rejected";
        
        const typeBadgeText = (currentLang === "th") ? entry.itemType : (entry.itemTypeEn || entry.itemType);
        const typeBadgeStyleClass = (entry.itemType === "โพสต์" || entry.itemTypeEn === "Post") ? "question" : "sell";

        const displayedReason = (entry.action === "approved") ? "-" : entry.reason;

        rowsHTML += `
          <tr>
            <td><span class="badge category-badge ${typeBadgeStyleClass}">${typeBadgeText}</span></td>
            <td><strong>${entry.itemTitle}</strong></td>
            <td>${entry.authorName}</td>
            <td>
              <span class="badge ${badgeClass}">
                ${resultText}
              </span>
            </td>
            <td class="table-reason" title="${displayedReason}">${displayedReason}</td>
            <td style="color: var(--text-muted); font-size: 0.8rem; font-weight: 500;">
              ${entry.reviewedAt} <span style="font-size: 0.75rem; opacity: 0.7;">(${entry.reviewedBy})</span>
            </td>
          </tr>
        `;
      });

      tableWrapper.innerHTML = `
        <table>
          <thead>
            <tr>
              <th data-translate="th-type">${translations[currentLang]["th-type"]}</th>
              <th data-translate="th-name">${translations[currentLang]["th-name"]}</th>
              <th data-translate="th-author">${translations[currentLang]["th-author"]}</th>
              <th data-translate="th-result">${translations[currentLang]["th-result"]}</th>
              <th data-translate="th-reason">${translations[currentLang]["th-reason"]}</th>
              <th data-translate="th-time">${translations[currentLang]["th-time"]}</th>
            </tr>
          </thead>
          <tbody>
            ${rowsHTML}
          </tbody>
        </table>
        
        <!-- Table Footer displaying row counts and export -->
        <div class="table-footer">
          <div class="table-total-count">
            <span data-translate="txt-showing">${translations[currentLang]["txt-showing"]}</span> 
            <strong>${filteredLogs.length}</strong> 
            <span data-translate="txt-items">${translations[currentLang]["txt-items"]}</span>
          </div>
          <button class="btn btn-export" onclick="exportHistoryCSV()" data-translate="btn-export">
            <i class="fa-solid fa-file-csv"></i> ${translations[currentLang]["btn-export"]}
          </button>
        </div>
      `;

      container.appendChild(tableWrapper);
    }

    // Interactive switch for combined filter state
    function applyHistoryFilter(type, value) {
      if (type === "status") {
        filterStatus = value;
      } else if (type === "type") {
        filterType = value;
      }
      renderActiveView();
    }

    // Helper: format standard category icons
    function getCategoryIcon(cat) {
      if (cat === "3d") return "fa-cube";
      if (cat === "audio") return "fa-volume-high";
      if (cat === "web") return "fa-globe";
      return "fa-cubes";
    }

    // Preview click action alert mockup
    function previewAsset(name) {
      alert(`[MOCK PREVIEW] Opening full asset package viewport and visual PBR renderer for: "${name}"`);
    }

    // Mock CSV export alert
    function exportHistoryCSV() {
      alert(`[SYSTEM ACTION] CSV report generated and downloaded successfully. Containing ${auditHistory.length} audit logs. File: audit_trail_export.csv`);
    }

    /* ==========================================================================
       E. Core Moderation Actions Logic (Smooth fades & state transitions)
       ========================================================================== */

    // 1. Approve item logic with smooth card exits (opacity 0.3s)
    function approveItem(id, type) {
      const cardEl = document.getElementById(id);
      
      if (cardEl) {
        cardEl.style.transition = "opacity 0.3s ease, transform 0.3s ease";
        cardEl.style.transform = "scale(0.95)";
        cardEl.style.opacity = "0";
      }

      setTimeout(() => {
        let titleName = "";
        let submitterName = "";
        let itemTypeString = "โพสต์";
        let itemTypeEnString = "Post";

        if (type === "post") {
          const itemIdx = pendingPosts.findIndex(p => p.id === id);
          if (itemIdx === -1) return;
          const post = pendingPosts[itemIdx];
          
          titleName = (currentLang === "th") ? post.contentTh.substring(0, 30) + "..." : post.contentEn.substring(0, 30) + "...";
          submitterName = post.authorName;
          
          pendingPosts.splice(itemIdx, 1);
        } else {
          const itemIdx = pendingAssets.findIndex(a => a.id === id);
          if (itemIdx === -1) return;
          const asset = pendingAssets[itemIdx];
          
          titleName = (currentLang === "th") ? asset.name_th : asset.name_en;
          submitterName = asset.submitter;
          itemTypeString = "Asset";
          itemTypeEnString = "Asset";
          
          pendingAssets.splice(itemIdx, 1);
        }

        stats.approved++;

        // Add to audit trail log
        const now = new Date();
        const formattedDate = `${String(now.getDate()).padStart(2, '0')}/${String(now.getMonth() + 1).padStart(2, '0')}/${now.getFullYear()} ${String(now.getHours()).padStart(2, '0')}:${String(now.getMinutes()).padStart(2, '0')}`;
        
        auditHistory.unshift({
          id: "audit_" + (auditHistory.length + 1),
          itemType: itemTypeString,
          itemTypeEn: itemTypeEnString,
          itemTitle: titleName,
          authorName: submitterName,
          action: "approved",
          reason: "-",
          reviewedAt: formattedDate,
          reviewedBy: "Mod-01"
        });

        updateStatsCounters();
        renderActiveView();

      }, 300);
    }

    // 2. Reject Item - Trigger dynamic modal overlay
    function triggerRejectItem(id, type) {
      let titleName = "";
      let submitterName = "";

      if (type === "post") {
        const post = pendingPosts.find(p => p.id === id);
        if (!post) return;
        titleName = (currentLang === "th") ? post.contentTh.substring(0, 35) + "..." : post.contentEn.substring(0, 35) + "...";
        submitterName = post.authorName;
      } else {
        const asset = pendingAssets.find(a => a.id === id);
        if (!asset) return;
        titleName = (currentLang === "th") ? asset.name_th : asset.name_en;
        submitterName = asset.submitter;
      }

      // Store reject target attributes
      rejectTarget = {
        id: id,
        type: type,
        name: titleName,
        author: submitterName
      };

      // Reset modal values
      document.getElementById("rejectModalItemName").textContent = titleName;
      document.getElementById("rejectionReasonSelect").value = "";
      
      const textarea = document.getElementById("rejectionReasonInput");
      textarea.value = "";
      textarea.required = false;
      textarea.placeholder = (currentLang === "th") ? "ระบุข้อมูลรายละเอียดเพิ่มเติม..." : "Write additional rejection details...";
      
      document.getElementById("btnConfirmReject").disabled = true;

      // Toggle overlay active
      document.getElementById("rejectModal").classList.add("active");
    }

    // Handle Dropdown change and enable/disable button + toggle required textarea
    function handleRejectionReasonChange() {
      const select = document.getElementById("rejectionReasonSelect");
      const textarea = document.getElementById("rejectionReasonInput");
      const submitBtn = document.getElementById("btnConfirmReject");
      
      if (select.value === "") {
        submitBtn.disabled = true;
        textarea.required = false;
      } else {
        submitBtn.disabled = false;
        
        // If "อื่นๆ" is selected, the textarea becomes required!
        if (select.value === "อื่นๆ") {
          textarea.required = true;
          textarea.placeholder = (currentLang === "th") ? "จำเป็นต้องกรอกรายละเอียดเหตุผลเพิ่มเติมเมื่อเลือกตัวเลือก 'อื่นๆ' *" : "You must specify your detailed reasons for selecting 'Other' *";
        } else {
          textarea.required = false;
          textarea.placeholder = (currentLang === "th") ? "รายละเอียดเพิ่มเติม (ระบุหรือไม่ระบุก็ได้)" : "Additional details (Optional)";
        }
      }
    }

    function handleRejectionTextareaInput() {
      handleRejectionReasonChange();
    }

    function closeRejectModal() {
      document.getElementById("rejectModal").classList.remove("active");
      rejectTarget = null;
    }

    // Submit rejection parameters
    function submitRejection(e) {
      e.preventDefault();
      
      if (!rejectTarget) return;

      const select = document.getElementById("rejectionReasonSelect");
      const textarea = document.getElementById("rejectionReasonInput");
      
      if (select.value === "") return;
      if (select.value === "อื่นๆ" && textarea.value.trim() === "") return;

      // Construct final reason string
      let finalReason = select.value;
      if (select.value === "อื่นๆ") {
        finalReason = (currentLang === "th") ? `อื่นๆ: ${textarea.value.trim()}` : `Other: ${textarea.value.trim()}`;
      } else if (textarea.value.trim() !== "") {
        finalReason = `${select.value} (${textarea.value.trim()})`;
      }

      const id = rejectTarget.id;
      const type = rejectTarget.type;
      const cardEl = document.getElementById(id);

      if (cardEl) {
        cardEl.style.transition = "opacity 0.3s ease, transform 0.3s ease";
        cardEl.style.transform = "scale(0.95)";
        cardEl.style.opacity = "0";
      }

      closeRejectModal();

      setTimeout(() => {
        let itemTypeString = "โพสต์";
        let itemTypeEnString = "Post";

        if (type === "post") {
          const idx = pendingPosts.findIndex(p => p.id === id);
          if (idx !== -1) pendingPosts.splice(idx, 1);
        } else {
          const idx = pendingAssets.findIndex(a => a.id === id);
          if (idx !== -1) pendingAssets.splice(idx, 1);
          itemTypeString = "Asset";
          itemTypeEnString = "Asset";
        }

        stats.rejected++;

        // Add details to audit history
        const now = new Date();
        const formattedDate = `${String(now.getDate()).padStart(2, '0')}/${String(now.getMonth() + 1).padStart(2, '0')}/${now.getFullYear()} ${String(now.getHours()).padStart(2, '0')}:${String(now.getMinutes()).padStart(2, '0')}`;

        auditHistory.unshift({
          id: "audit_" + (auditHistory.length + 1),
          itemType: itemTypeString,
          itemTypeEn: itemTypeEnString,
          itemTitle: rejectTarget.name,
          authorName: rejectTarget.author,
          action: "rejected",
          reason: finalReason,
          reviewedAt: formattedDate,
          reviewedBy: "Mod-01"
        });

        updateStatsCounters();
        renderActiveView();

      }, 300);
    }

    /* ==========================================================================
       F. Language Localization Logic
       ========================================================================== */
    function toggleLanguage() {
      currentLang = (currentLang === "th") ? "en" : "th";

      // Translate DOM nodes with data-translate attributes
      const translatable = document.querySelectorAll("[data-translate]");
      translatable.forEach(el => {
        const key = el.getAttribute("data-translate");
        if (translations[currentLang][key]) {
          el.textContent = translations[currentLang][key];
        }
      });

      // Special Translate placeholders & elements
      document.getElementById("loginEmail").placeholder = (currentLang === "th") ? "mod@assetverse.com" : "mod@assetverse.com";
      document.getElementById("loginPassword").placeholder = (currentLang === "th") ? "••••••••" : "••••••••";
      
      // Update global language button text indicators
      const buttons = document.querySelectorAll(".lang-toggle-btn");
      buttons.forEach(btn => {
        btn.querySelector("span").textContent = (currentLang === "th") ? "EN" : "TH";
      });

      // Update dropdown option elements in Rejection Modal
      const select = document.getElementById("rejectionReasonSelect");
      const optPlaceholder = select.options[0];
      const opt1 = select.options[1];
      const opt2 = select.options[2];
      const opt3 = select.options[3];
      const opt4 = select.options[4];
      const opt5 = select.options[5];

      optPlaceholder.text = translations[currentLang]["opt-placeholder"];
      opt1.text = translations[currentLang]["opt-reason-1"];
      opt2.text = translations[currentLang]["opt-reason-2"];
      opt3.text = translations[currentLang]["opt-reason-3"];
      opt4.text = translations[currentLang]["opt-reason-4"];
      opt5.text = translations[currentLang]["opt-reason-5"];

      // Re-render active queues and cards
      renderActiveView();
    }

  </script>
</body>
</html>
