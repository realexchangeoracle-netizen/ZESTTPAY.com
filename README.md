# ZESTTPAY.com<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="utf-8" />
  <title>Dashboard - ZestPay</title>

  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css" />

  <style>
    /* BODY & GLOBAL */
    body {
      font-family: 'Segoe UI', Arial, sans-serif;
      margin: 0;
      background: linear-gradient(135deg, #000000, #000000);
      color: #222;
      min-height: 100vh;
      transition: background 0.6s ease;
      -webkit-font-smoothing: antialiased;
      -moz-osx-font-smoothing: grayscale;
    }

    @media (max-width: 600px) {
      body {
        background: linear-gradient(180deg, #e6e7e5, #ffffff);
      }
    }

    /* HEADER */
    .top {
      background: linear-gradient(135deg, #111, #222);
      color: #fff;
      padding: 16px 30px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      box-shadow: 0 2px 8px rgba(0, 0, 0, 0.4);
      position: sticky;
      top: 0;
      z-index: 10;
      flex-wrap: wrap;
    }

    .top strong {
      font-size: 22px;
      letter-spacing: 1px;
      color: #00c853;
      font-weight: 700;
      user-select: none;
    }

    nav {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
    }

    nav a {
      color: #fff;
      text-decoration: none;
      font-weight: 500;
      font-size: 15px;
      display: inline-flex;
      align-items: center;
      transition: color 0.3s ease, transform 0.2s ease;
      padding: 6px 10px;
      border-radius: 8px;
      user-select: none;
    }

    nav a i {
      margin-right: 6px;
    }

    nav a:hover,
    nav a:focus {
      color: #00c853;
      background: rgba(0, 200, 83, 0.15);
      transform: scale(1.05);
      outline: none;
    }

    /* CONTAINER */
    .container {
      padding: 30px;
      max-width: 1200px;
      margin: 0 auto;
      min-height: calc(100vh - 88px);
      transition: padding 0.3s ease;
    }

    @media (max-width: 600px) {
      .container {
        padding: 20px 15px;
      }
    }

    /* GRID */
    .grid {
      display: grid;
      grid-template-columns: 1fr 320px;
      gap: 22px;
      transition: all 0.3s ease;
    }

    @media (max-width: 992px) {
      .grid {
        grid-template-columns: 1fr;
      }
    }

    /* CARDS */
    .card {
      background: #fff;
      padding: 22px;
      border-radius: 14px;
      box-shadow: 0 6px 20px rgba(0, 0, 0, 0.08);
      margin-bottom: 20px;
      transition: transform 0.2s ease, box-shadow 0.2s ease;
      user-select: none;
    }

    .card:hover,
    .card:focus-within {
      transform: translateY(-3px);
      box-shadow: 0 10px 28px rgba(0, 0, 0, 0.12);
    }

    .card h3,
    .card h4 {
      margin: 0 0 14px;
      font-weight: 600;
      color: #333;
      border-bottom: 1px solid #eee;
      padding-bottom: 8px;
      display: flex;
      align-items: center;
      font-size: 18px;
      user-select: text;
    }

    .card h3 i,
    .card h4 i {
      margin-right: 8px;
      color: #00c853;
    }

    /* LINKS inside cards */
    .card a {
      color: #00c853;
      text-decoration: none;
      font-weight: 600;
      display: inline-flex;
      gap: 6px;
      align-items: center;
      transition: color 0.3s ease, transform 0.2s ease;
    }

    .card a:hover,
    .card a:focus {
      color: #009c3d;
      transform: scale(1.05);
      outline: none;
    }

    /* BUTTONS */
    .btn {
      padding: 9px 16px;
      background: #00c853;
      color: #fff;
      border-radius: 8px;
      text-decoration: none;
      font-weight: 600;
      transition: background 0.3s ease, transform 0.2s ease;
      cursor: pointer;
      user-select: none;
      border: none;
      display: inline-flex;
      align-items: center;
      gap: 6px;
    }

    .btn:hover,
    .btn:focus {
      background: #009c3d;
      transform: scale(1.05);
      outline: none;
    }

    /* MODALS */
    .modal {
      position: fixed;
      top: 0;
      left: 0;
      right: 0;
      bottom: 0;
      background: rgba(0, 0, 0, 0.6);
      display: flex;
      justify-content: center;
      align-items: center;
      visibility: hidden;
      opacity: 0;
      transition: visibility 0s 0.3s, opacity 0.3s ease;
      z-index: 1000;
      user-select: none;
    }

    .modal.show {
      visibility: visible;
      opacity: 1;
      transition-delay: 0s;
    }

    .modal-content {
      background: #fff;
      padding: 30px;
      border-radius: 12px;
      text-align: center;
      max-width: 320px;
      width: 90%;
      box-shadow: 0 6px 20px rgba(0, 0, 0, 0.3);
      user-select: text;
      outline: none;
    }

    .modal-content h3 {
      margin: 0 0 10px;
    }

    .modal-content p {
      margin-bottom: 15px;
    }

    .modal-content .btn {
      margin: 6px;
    }

    /* ZestPay Loader */
    .loading {
      display: flex;
      justify-content: center;
      gap: 4px;
      margin-bottom: 15px;
      user-select: none;
    }

    .loading span {
      display: inline-block;
      font-size: 26px;
      font-weight: bold;
      color: #00c853;
      animation: bounce 1.2s infinite;
    }

    .loading span:nth-child(2) {
      animation-delay: 0.2s;
    }

    .loading span:nth-child(3) {
      animation-delay: 0.4s;
    }

    .loading span:nth-child(4) {
      animation-delay: 0.6s;
    }

    .loading span:nth-child(5) {
      animation-delay: 0.8s;
    }

    .loading span:nth-child(6) {
      animation-delay: 1s;
    }

    .loading span:nth-child(7) {
      animation-delay: 1.2s;
    }

    @keyframes bounce {
      0%,
      80%,
      100% {
        transform: scale(0.8);
        opacity: 0.5;
      }

      40% {
        transform: scale(1.3);
        opacity: 1;
      }
    }

    /* Global full-screen loader */
    #globalLoader {
      position: fixed;
      top: 0;
      left: 0;
      right: 0;
      bottom: 0;
      background: rgba(255, 255, 255, 0.9);
      display: flex;
      justify-content: center;
      align-items: center;
      visibility: hidden;
      opacity: 0;
      transition: 0.3s ease;
      z-index: 2000;
      user-select: none;
    }

    #globalLoader.show {
      visibility: visible;
      opacity: 1;
    }

    /* OFFLINE MODAL */
    #offlineModal .modal-content h3 {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
      font-weight: 700;
      color: #d32f2f;
      user-select: none;
    }

    /* Responsive Design */
    @media (max-width: 992px) {
      .grid {
        grid-template-columns: 1fr;
      }

      .top {
        flex-direction: column;
        align-items: flex-start;
        gap: 10px;
      }

      nav a {
        margin-left: 0;
      }
    }

    @media (max-width: 600px) {
      .top strong {
        font-size: 20px;
      }

      nav a {
        font-size: 14px;
        padding: 5px 8px;
      }

      .card {
        padding: 16px;
        border-radius: 10px;
      }

      .modal-content {
        padding: 20px;
        max-width: 90%;
      }
    }

    /* AI Chat Widget - WhatsApp Style */

    #aiWidget {
      position: fixed;
      bottom: 20px;
      right: 20px;
      width: 380px;
      max-width: 95vw;
      height: 500px;
      background: #f0f2f5;
      border-radius: 16px;
      box-shadow: 0 10px 30px rgba(0, 0, 0, 0.15);
      display: flex;
      flex-direction: column;
      overflow: hidden;
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      z-index: 3000;
      user-select: none;
      transition: height 0.3s, bottom 0.3s ease;
      border: 1px solid #ddd;
    }

    #aiHeader {
      background: #010102;
      color: white;
      padding: 14px 20px;
      font-weight: 700;
      font-size: 18px;
      display: flex;
      align-items: center;
      gap: 10px;
      cursor: pointer;
      user-select: none;
      user-drag: none;
      border-bottom: 1px solid #054d44;
    }

    #aiHeader:hover,
    #aiHeader:focus {
      background: #064d44;
      outline: none;
    }

    #aiHeader i {
      font-size: 22px;
    }

    /* Collapsed Chat: just header shown */
    #aiWidget.collapsed {
      height: 56px;
      box-shadow: 0 10px 25px rgba(0, 0, 0, 0.12);
    }

    #aiWidget.collapsed #aiChat {
      display: none;
    }

    #aiChat {
      flex-grow: 1;
      display: flex;
      flex-direction: column;
      padding: 20px;
      background: #e5ddd5;
      background-image: url('https://user-images.githubusercontent.com/15075759/28719144-86dc0f70-73b1-11e7-911d-60d70fcded21.png');
      overflow: hidden;
    }

    #chatMessages {
      flex-grow: 1;
      overflow-y: auto;
      padding-right: 10px;
      -webkit-overflow-scrolling: touch;
      scrollbar-width: thin;
      scrollbar-color: #075e54 #e1e5eb;
      display: flex;
      flex-direction: column;
    }

    #chatMessages::-webkit-scrollbar {
      width: 8px;
    }

    #chatMessages::-webkit-scrollbar-track {
      background: #e1e5eb;
      border-radius: 8px;
    }

    #chatMessages::-webkit-scrollbar-thumb {
      background-color: #075e54;
      border-radius: 8px;
    }

    /* Chat bubbles - WhatsApp Style */

    .chat-message {
      max-width: 75%;
      margin-bottom: 14px;
      padding: 12px 18px;
      border-radius: 7.5px;
      font-size: 14px;
      line-height: 1.4;
      user-select: text;
      word-wrap: break-word;
      position: relative;
      box-shadow: 0 1px 0.5px rgba(0, 0, 0, 0.13);
      white-space: pre-line;
      -webkit-user-select: text;
      -moz-user-select: text;
      -ms-user-select: text;
      transition: transform 0.2s ease;
      display: flex;
      flex-direction: column;
    }

    .chat-message:hover {
      transform: translateY(-1px);
    }

    .chat-message.user {
      background: #dcf8c6;
      color: #303030;
      align-self: flex-end;
      border-bottom-right-radius: 2px;
    }

    .chat-message.ai {
      background: #fff;
      color: #303030;
      align-self: flex-start;
      border-bottom-left-radius: 2px;
    }

    /* Message timestamp */
    .chat-message .timestamp {
      font-size: 11px;
      color: #999;
      position: absolute;
      bottom: 4px;
      right: 8px;
      display: none;
    }

    .chat-message:hover .timestamp {
      display: block;
    }

    .chat-message.user .timestamp {
      left: 8px;
      right: auto;
    }

    /* Three-dot menu */
    .chat-message .message-menu {
      position: absolute;
      top: 5px;
      opacity: 0;
      transition: opacity 0.2s ease;
    }

    .chat-message.user .message-menu {
      left: 5px;
    }

    .chat-message.ai .message-menu {
      right: 5px;
    }

    .chat-message:hover .message-menu {
      opacity: 1;
    }

    .message-menu-btn {
      background: transparent;
      border: none;
      color: #666;
      cursor: pointer;
      font-size: 16px;
      padding: 3px;
      border-radius: 50%;
      width: 24px;
      height: 24px;
      display: flex;
      align-items: center;
      justify-content: center;
      transition: background 0.2s ease;
    }

    .message-menu-btn:hover {
      background: rgba(0, 0, 0, 0.1);
    }

    .message-menu-dropdown {
      position: absolute;
      top: 100%;
      background: white;
      border-radius: 6px;
      box-shadow: 0 2px 10px rgba(0, 0, 0, 0.15);
      display: none;
      z-index: 10;
      overflow: hidden;
      min-width: 150px;
    }

    .chat-message.user .message-menu-dropdown {
      left: 0;
    }

    .chat-message.ai .message-menu-dropdown {
      right: 0;
    }

    .message-menu-dropdown.show {
      display: block;
    }

    .message-menu-item {
      padding: 10px 15px;
      cursor: pointer;
      font-size: 14px;
      display: flex;
      align-items: center;
      gap: 10px;
      transition: background 0.2s ease;
    }

    .message-menu-item:hover {
      background: #f5f5f5;
    }

    .message-menu-item i {
      width: 16px;
      text-align: center;
    }

    /* Typing indicator with bouncing dots */
    .typing-indicator {
      display: flex;
      align-items: center;
      padding: 12px 18px;
      background: #fff;
      border-radius: 7.5px;
      border-bottom-left-radius: 2px;
      max-width: 75%;
      margin-bottom: 14px;
      box-shadow: 0 1px 0.5px rgba(0, 0, 0, 0.13);
      align-self: flex-start;
    }

    .typing-indicator span {
      height: 8px;
      width: 8px;
      background-color: #888;
      border-radius: 50%;
      display: inline-block;
      margin: 0 2px;
      animation: typing 1.4s infinite;
    }

    .typing-indicator span:nth-child(1) {
      animation-delay: 0s;
    }

    .typing-indicator span:nth-child(2) {
      animation-delay: 0.2s;
    }

    .typing-indicator span:nth-child(3) {
      animation-delay: 0.4s;
    }

    @keyframes typing {
      0%, 60%, 100% {
        transform: translateY(0);
        opacity: 0.7;
      }
      30% {
        transform: translateY(-10px);
        opacity: 1;
      }
    }

    /* Chat input area - WhatsApp Style */

    #chatInputContainer {
      display: flex;
      gap: 10px;
      margin-top: 15px;
      padding: 10px;
      background: #f0f2f5;
      border-top: 1px solid #ddd;
    }

    #chatInput {
      flex-grow: 1;
      resize: none;
      padding: 12px 16px;
      font-size: 15px;
      border: 1px solid #ddd;
      border-radius: 20px;
      outline-offset: 2px;
      transition: border-color 0.3s ease;
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      line-height: 1.4;
      height: 44px;
      min-height: 44px;
      max-height: 120px;
      overflow-y: auto;
      background: white;
    }

    #chatInput:focus {
      border-color: #075e54;
      box-shadow: 0 0 9px rgba(7, 94, 84, 0.2);
    }

    #chatSendBtn {
      background: #075e54;
      border: none;
      color: white;
      font-weight: 700;
      padding: 0 20px;
      border-radius: 20px;
      cursor: pointer;
      user-select: none;
      transition: background-color 0.3s ease, transform 0.2s ease;
      flex-shrink: 0;
      font-size: 16px;
      display: flex;
      align-items: center;
      justify-content: center;
      min-width: 48px;
      height: 44px;
    }

    #chatSendBtn:disabled {
      background: #c8e6c9;
      cursor: not-allowed;
      transform: none;
    }

    #chatSendBtn:hover:not(:disabled),
    #chatSendBtn:focus:not(:disabled) {
      background: #064d44;
      outline: none;
      transform: scale(1.05);
    }

    /* Edit input */
    .edit-input {
      width: 100%;
      padding: 8px 12px;
      border: 1px solid #075e54;
      border-radius: 4px;
      font-family: inherit;
      font-size: 14px;
      resize: none;
      outline: none;
    }

    .edit-actions {
      display: flex;
      gap: 8px;
      margin-top: 8px;
    }

    .edit-actions button {
      padding: 6px 12px;
      border-radius: 4px;
      border: none;
      cursor: pointer;
      font-size: 13px;
      font-weight: 600;
      transition: all 0.2s ease;
    }

    .edit-save {
      background: #075e54;
      color: white;
    }

    .edit-save:hover {
      background: #064d44;
    }

    .edit-cancel {
      background: #e0e0e0;
      color: #333;
    }

    .edit-cancel:hover {
      background: #d0d0d0;
    }

    /* Responsive AI widget */

    @media (max-width: 600px) {
      #aiWidget {
        width: 95vw;
        right: 2.5vw;
        bottom: 15px;
        height: 450px;
      }
    }
  </style>
</head>

<body>
  <!-- Top bar -->
  <div class="top" role="banner">
    <div><strong><i class="fa-solid fa-bolt" aria-hidden="true"></i> ZestPay</strong></div>
    <nav role="navigation" aria-label="Primary">
      <a href="/profile"><i class="fa-solid fa-user" aria-hidden="true"></i> Profile</a>
      <a href="/settings"><i class="fa-solid fa-gear" aria-hidden="true"></i> Settings</a>
      <a href="/rates"><i class="fa-solid fa-chart-line" aria-hidden="true"></i> Rates</a>
      <a href="/cards"><i class="fa-solid fa-credit-card" aria-hidden="true"></i> Cards</a>
      <a href="#" id="logoutBtn" role="button" aria-haspopup="dialog"><i class="fa-solid fa-right-from-bracket" aria-hidden="true"></i>
        Logout</a>
    </nav>
  </div>

  <!-- Main container -->
  <main class="container" role="main">
    <h2 id="welcome" tabindex="-1" style="color:#333; margin-bottom:20px;">Welcome</h2>
    <div class="grid">
      <!-- Left side -->
      <section aria-label="User Account Information">
        <div class="card" tabindex="0" aria-live="polite" aria-relevant="additions">
          <h3><i class="fa-solid fa-id-card" aria-hidden="true"></i> Account</h3>
          <div id="accountInfo" class="profile-box">
            <p>Loading profile...</p>
          </div>
        </div>

        <div class="card" tabindex="0">
          <h3><i class="fa-solid fa-chart-line" aria-hidden="true"></i> Rates</h3>
          <p>📊 Coming soon — live rates &amp; charts will appear here.</p>
        </div>

        <div class="card" tabindex="0">
          <h3><i class="fa-solid fa-credit-card" aria-hidden="true"></i> Cards</h3>
          <p>💳 Coming soon — card management UI.</p>
        </div>
      </section>

      <!-- Right side -->
      <aside aria-label="Quick actions and profile summary">
        <div class="card" tabindex="0">
          <h4><i class="fa-solid fa-bolt" aria-hidden="true"></i> Quick actions</h4>
          <p><a href="/settings" tabindex="0">⚙️ Edit Profile</a></p>
          <p><a href="/rates" tabindex="0">📈 View Rates</a></p>
        </div>

        <div class="card" tabindex="0" aria-live="polite" aria-relevant="additions">
          <h4><i class="fa-solid fa-user-circle" aria-hidden="true"></i> Profile Summary</h4>
          <div id="profileSummary">Loading...</div>
        </div>
      </aside>
    </div>
  </main>

  <!-- Logout Modal -->
  <div id="logoutModal" class="modal" role="dialog" aria-modal="true" aria-labelledby="logoutTitle" aria-describedby="logoutDesc"
    tabindex="-1">
    <div class="modal-content" id="modalContent">
      <h3 id="logoutTitle">Logout</h3>
      <p id="logoutDesc">Are you sure you want to logout?</p>
      <button class="btn" onclick="confirmLogout()" aria-label="Confirm logout">Yes</button>
      <button class="btn" style="background:#777;" onclick="closeModal()" aria-label="Cancel logout">Cancel</button>
    </div>
  </div>

  <!-- Global Loader -->
  <div id="globalLoader" aria-live="assertive" aria-busy="true" role="alert" aria-label="Loading">
    <div class="loading" aria-hidden="true">
      <span>Z</span><span>E</span><span>S</span><span>T</span><span>P</span><span>A</span><span>Y</span>
    </div>
  </div>

  <!-- No Internet Modal -->
  <div id="offlineModal" class="modal" role="alertdialog" aria-modal="true" aria-labelledby="offlineTitle" aria-describedby="offlineDesc"
    tabindex="-1">
    <div class="modal-content">
      <h3 id="offlineTitle" style="color:red;">
        <i class="fa-solid fa-wifi" aria-hidden="true"></i> No Internet
      </h3>
      <p id="offlineDesc">Please check your data connection to continue.</p>
      <button class="btn" onclick="closeOffline()" aria-label="Close no internet modal">OK</button>
    </div>
  </div>

  <!-- AI Chat Widget -->
  <section id="aiWidget" class="collapsed" role="complementary" aria-label="ZestPay AI Assistant Chat" aria-expanded="false"
    tabindex="0">
    <header id="aiHeader" tabindex="0" role="button" aria-controls="aiChat" aria-expanded="false"
      aria-describedby="aiDesc" aria-label="Toggle AI chat window">
      <i class="fa-solid fa-robot" aria-hidden="true"></i> ZestPay AI Assistant
      <span aria-hidden="true" style="margin-left:auto; font-size:18px;" id="aiToggleIcon">&#9650;</span>
    </header>
    <div id="aiChat" aria-live="polite" aria-atomic="true" role="region" aria-hidden="true">
      <div id="chatMessages" tabindex="0" aria-label="Chat messages"></div>
      <form id="chatForm" autocomplete="off" style="display:flex; margin-top: 15px;" aria-label="Send message to AI assistant">
        <textarea id="chatInput" rows="1" placeholder="Ask me anything..." aria-label="Type your message"></textarea>
        <button id="chatSendBtn" type="submit" disabled aria-label="Send message">
          <i class="fa-solid fa-paper-plane"></i>
        </button>
      </form>
    </div>
  </section>

 <script>
  // Profile loading
  async function loadProfile() {
    try {
      const res = await fetch('/api/profile');
      if (res.status === 401) {
        window.location.href = '/login';
        return;
      }
      const j = await res.json();
      if (j.status !== 'ok') {
        document.getElementById('accountInfo').innerText = 'Could not load profile';
        return;
      }
      const p = j.profile;
      const name = (p.firstName || p.email).trim();
      document.getElementById('welcome').textContent = 'Welcome, ' + name;
      document.getElementById('accountInfo').innerHTML = `
        <p><strong>Name:</strong> ${p.firstName || '-'} ${p.lastName || ''}</p>
        <p><strong>Email:</strong> ${p.email}</p>
        <p><strong>Phone:</strong> ${p.phone || '-'}</p>
        <p><strong>Referral:</strong> ${p.referral || '-'}</p>
      `;
      document.getElementById('profileSummary').innerHTML = `
        <p><strong>${p.firstName || p.email}</strong></p>
        <p>${p.email}</p>
      `;
    } catch (e) {
      document.getElementById('accountInfo').innerText = 'Could not load profile';
    }
  }
  loadProfile();

  // Logout modal logic
  const logoutBtn = document.getElementById("logoutBtn");
  const logoutModal = document.getElementById("logoutModal");
  const modalContent = document.getElementById("modalContent");

  logoutBtn.addEventListener("click", e => {
    e.preventDefault();
    if (!navigator.onLine) {
      showOffline();
      return;
    }
    logoutModal.classList.add("show");
    logoutModal.focus();
  });

  function closeModal() {
    logoutModal.classList.remove("show");
    logoutBtn.focus();
  }

  function confirmLogout() {
    modalContent.innerHTML = `
      <div class="loading" aria-hidden="true">
        <span>Z</span><span>E</span><span>S</span><span>T</span><span>P</span><span>A</span><span>Y</span>
      </div>
      <p style="color:#555;">Logging you out...</p>
    `;
    setTimeout(() => {
      window.location.href = "/login";
    }, 2500);
  }

  // Global loader for links and buttons except logoutBtn
  const globalLoader = document.getElementById("globalLoader");
  document.querySelectorAll("a, .btn").forEach(el => {
    el.addEventListener("click", function (e) {
      const href = el.getAttribute("href");
      if (href && href !== "#" && el.id !== "logoutBtn") {
        if (!navigator.onLine) {
          e.preventDefault();
          showOffline();
          return;
        }
        e.preventDefault();
        globalLoader.classList.add("show");
        setTimeout(() => {
          window.location.href = href;
        }, 2000);
      }
    });
  });

  // Offline modal
  const offlineModal = document.getElementById("offlineModal");
  function showOffline() {
    offlineModal.classList.add("show");
    offlineModal.focus();
  }
  function closeOffline() {
    offlineModal.classList.remove("show");
    logoutBtn.focus();
  }

  // AI Chat Widget - WhatsApp Style
  const aiWidget = document.getElementById('aiWidget');
  const aiHeader = document.getElementById('aiHeader');
  const aiChat = document.getElementById('aiChat');
  const aiToggleIcon = document.getElementById('aiToggleIcon');
  const chatMessages = document.getElementById('chatMessages');
  const chatForm = document.getElementById('chatForm');
  const chatInput = document.getElementById('chatInput');
  const chatSendBtn = document.getElementById('chatSendBtn');

  // 🔊 Add AI reply sound
  const aiSound = new Audio("https://cdn.pixabay.com/download/audio/2022/03/15/audio_7abf021b8a.mp3?filename=interface-124464.mp3");

  // Toggle Chat
  function toggleChat() {
    const isCollapsed = aiWidget.classList.contains('collapsed');
    if (isCollapsed) {
      aiWidget.classList.remove('collapsed');
      aiChat.style.display = 'flex';
      aiWidget.setAttribute('aria-expanded', 'true');
      aiHeader.setAttribute('aria-expanded', 'true');
      aiToggleIcon.innerHTML = '&#9650;';
      chatInput.focus();
      scrollToBottom();
    } else {
      aiWidget.classList.add('collapsed');
      aiChat.style.display = 'none';
      aiWidget.setAttribute('aria-expanded', 'false');
      aiHeader.setAttribute('aria-expanded', 'false');
      aiToggleIcon.innerHTML = '&#9660;';
      aiHeader.focus();
    }
  }

  aiHeader.addEventListener('click', toggleChat);
  aiHeader.addEventListener('keypress', (e) => {
    if (e.key === 'Enter' || e.key === ' ') {
      e.preventDefault();
      toggleChat();
    }
  });

  // Generate unique ID for messages
  function generateId() {
    return 'msg-' + Math.random().toString(36).substr(2, 9);
  }

  // Get current timestamp
  function getCurrentTime() {
    const now = new Date();
    return now.getHours().toString().padStart(2, '0') + ':' + now.getMinutes().toString().padStart(2, '0');
  }

  // Append chat message with WhatsApp style
  function appendMessage(content, sender = 'ai') {
    const messageId = generateId();
    const messageDiv = document.createElement('div');
    messageDiv.classList.add('chat-message', sender);
    messageDiv.id = messageId;
    
    const messageContent = document.createElement('div');
    messageContent.classList.add('message-content');
    messageContent.textContent = content;
    
    const timestamp = document.createElement('span');
    timestamp.classList.add('timestamp');
    timestamp.textContent = getCurrentTime();
    
    // Three-dot menu for both AI and user messages
    const menuDiv = document.createElement('div');
    menuDiv.classList.add('message-menu');
    
    const menuBtn = document.createElement('button');
    menuBtn.classList.add('message-menu-btn');
    menuBtn.innerHTML = '<i class="fa-solid fa-ellipsis-vertical"></i>';
    
    const menuDropdown = document.createElement('div');
    menuDropdown.classList.add('message-menu-dropdown');
    
    // Copy option
    const copyOption = document.createElement('div');
    copyOption.classList.add('message-menu-item');
    copyOption.innerHTML = '<i class="fa-solid fa-copy"></i> Copy';
    copyOption.addEventListener('click', () => {
      navigator.clipboard.writeText(content);
      menuDropdown.classList.remove('show');
    });
    
    // Edit option (only for user messages)
    if (sender === 'user') {
      const editOption = document.createElement('div');
      editOption.classList.add('message-menu-item');
      editOption.innerHTML = '<i class="fa-solid fa-pen"></i> Edit';
      editOption.addEventListener('click', () => {
        editMessage(messageId, content);
        menuDropdown.classList.remove('show');
      });
      menuDropdown.appendChild(editOption);
    }
    
    // Delete option
    const deleteOption = document.createElement('div');
    deleteOption.classList.add('message-menu-item');
    deleteOption.innerHTML = '<i class="fa-solid fa-trash"></i> Delete';
    deleteOption.addEventListener('click', () => {
      deleteMessage(messageId);
      menuDropdown.classList.remove('show');
    });
    
    menuDropdown.appendChild(copyOption);
    menuDropdown.appendChild(deleteOption);
    
    menuBtn.addEventListener('click', (e) => {
      e.stopPropagation();
      // Close all other dropdowns
      document.querySelectorAll('.message-menu-dropdown').forEach(dropdown => {
        if (dropdown !== menuDropdown) {
          dropdown.classList.remove('show');
        }
      });
      menuDropdown.classList.toggle('show');
    });
    
    menuDiv.appendChild(menuBtn);
    menuDiv.appendChild(menuDropdown);
    
    messageDiv.appendChild(messageContent);
    messageDiv.appendChild(timestamp);
    messageDiv.appendChild(menuDiv);
    
    chatMessages.appendChild(messageDiv);
    scrollToBottom();
    
    // Play sound when AI message is displayed
    if (sender === 'ai') {
      aiSound.play().catch(e => console.log('Sound play failed:', e));
    }
    
    return messageId;
  }

  // Edit message
  function editMessage(messageId, originalContent) {
    const messageElement = document.getElementById(messageId);
    if (!messageElement) return;
    
    const messageContent = messageElement.querySelector('.message-content');
    const originalText = messageContent.textContent;
    
    // Create edit form
    const editForm = document.createElement('div');
    editForm.classList.add('edit-form');
    
    const editInput = document.createElement('textarea');
    editInput.classList.add('edit-input');
    editInput.value = originalText;
    editInput.rows = 2;
    
    const editActions = document.createElement('div');
    editActions.classList.add('edit-actions');
    
    const saveBtn = document.createElement('button');
    saveBtn.classList.add('edit-save');
    saveBtn.textContent = 'Save';
    
    const cancelBtn = document.createElement('button');
    cancelBtn.classList.add('edit-cancel');
    cancelBtn.textContent = 'Cancel';
    
    editActions.appendChild(saveBtn);
    editActions.appendChild(cancelBtn);
    
    editForm.appendChild(editInput);
    editForm.appendChild(editActions);
    
    // Replace content with edit form
    messageContent.style.display = 'none';
    messageElement.querySelector('.message-menu').style.display = 'none';
    messageElement.appendChild(editForm);
    
    // Focus on input
    editInput.focus();
    editInput.setSelectionRange(editInput.value.length, editInput.value.length);
    
    // Save edit
    saveBtn.addEventListener('click', () => {
      const newContent = editInput.value.trim();
      if (newContent) {
        messageContent.textContent = newContent;
        messageContent.style.display = 'block';
        messageElement.querySelector('.message-menu').style.display = 'block';
        messageElement.removeChild(editForm);
        
        // Update timestamp
        const timestamp = messageElement.querySelector('.timestamp');
        timestamp.textContent = getCurrentTime();
        
        // If it's a user message, resend to AI
        if (messageElement.classList.contains('user')) {
          sendMessageToAI(newContent, true);
        }
      }
    });
    
    // Cancel edit
    cancelBtn.addEventListener('click', () => {
      messageContent.style.display = 'block';
      messageElement.querySelector('.message-menu').style.display = 'block';
      messageElement.removeChild(editForm);
    });
    
    // Handle Enter key in edit input
    editInput.addEventListener('keydown', (e) => {
      if (e.key === 'Enter' && !e.shiftKey) {
        e.preventDefault();
        saveBtn.click();
      }
    });
  }

  // Delete message
  function deleteMessage(messageId) {
    const messageElement = document.getElementById(messageId);
    if (messageElement) {
      messageElement.remove();
    }
  }

  // Show typing indicator with bouncing dots
  function showTypingIndicator() {
    const typingDiv = document.createElement('div');
    typingDiv.classList.add('typing-indicator');
    typingDiv.id = 'typingIndicator';
    
    for (let i = 0; i < 3; i++) {
      const dot = document.createElement('span');
      typingDiv.appendChild(dot);
    }
    
    chatMessages.appendChild(typingDiv);
    scrollToBottom();
    return typingDiv;
  }

  function scrollToBottom() {
    chatMessages.scrollTop = chatMessages.scrollHeight;
  }

  // Enable/disable send button based on input
  chatInput.addEventListener('input', () => {
    chatSendBtn.disabled = chatInput.value.trim().length === 0;
    autoResizeTextarea(chatInput);
  });

  // Auto resize textarea height
  function autoResizeTextarea(textarea) {
    textarea.style.height = 'auto';
    textarea.style.height = textarea.scrollHeight + 'px';
  }
  autoResizeTextarea(chatInput);

  // Send message to AI backend
  async function sendMessageToAI(text, isEdit = false) {
    const message = text.trim();
    if (!message) return;

    // Show typing indicator with bouncing dots
    const typingIndicator = showTypingIndicator();

    try {
      const response = await fetch('/api/ai', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json'
        },
        body: JSON.stringify({ prompt: message })
      });

      if (!response.ok) throw new Error('Network response was not ok');

      const data = await response.json();

      // Remove typing indicator
      typingIndicator.remove();

      if (data.action === 'redirect' && data.redirect_url) {
        appendMessage(data.reply, 'ai');
        setTimeout(() => {
          window.location.href = data.redirect_url;
        }, 1500);
      } else if (data.action === 'message' && data.reply) {
        appendMessage(data.reply, 'ai');
      } else if (data.error) {
        appendMessage(`Error: ${data.error}`, 'ai');
      } else {
        appendMessage("Sorry, I didn't understand that.", 'ai');
      }
    } catch (err) {
      typingIndicator.remove();
      appendMessage('Sorry, something went wrong. Please try again later.', 'ai');
    }
  }

  // Send message function
  function sendMessage(text) {
    const message = text.trim();
    if (!message) return;

    appendMessage(message, 'user');
    chatInput.value = '';
    chatSendBtn.disabled = true;
    autoResizeTextarea(chatInput);

    sendMessageToAI(message);
  }

  // Event listeners for sending messages
  chatForm.addEventListener('submit', e => {
    e.preventDefault();
    const msg = chatInput.value.trim();
    if (msg.length === 0) return;
    sendMessage(msg);
  });

  // Close dropdowns when clicking outside
  document.addEventListener('click', (e) => {
    if (!e.target.closest('.message-menu')) {
      document.querySelectorAll('.message-menu-dropdown').forEach(dropdown => {
        dropdown.classList.remove('show');
      });
    }
  });

  // Initial state: collapsed
  aiWidget.classList.add('collapsed');
  aiChat.style.display = 'none';
  chatSendBtn.disabled = true;
</script>

</body>

</html>
