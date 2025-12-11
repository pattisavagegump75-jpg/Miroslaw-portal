<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Crypto Portal — Miroslaw Jakuzs</title>
  <style>
    :root{
      --bg:#f7f9fb;
      --card:#ffffff;
      --muted:#8b98a6;
      --primary:#1f66d0;
      --accent:#ef5b2d;
      --success:#2ba84a;
      --shadow: 0 6px 18px rgba(23,40,60,0.08);
      font-family: Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
    }
    *{box-sizing:border-box}
    body{
      margin:0;
      min-height:100vh;
      display:flex;
      align-items:center;
      justify-content:center;
      background:linear-gradient(180deg,var(--bg),#ffffff 60%);
      padding:24px;
      color:#102027;
    }
    .container{
      width:100%;
      max-width:420px;
      background:var(--card);
      border-radius:14px;
      box-shadow:var(--shadow);
      padding:28px;
    }

    /* Header */
    .brand{
      display:flex;
      align-items:center;
      gap:16px;
      margin-bottom:10px;
    }
    .brand .avatar{
      width:64px;
      height:64px;
      border-radius:50%;
      background: #2f7fb8;
      display:flex;
      align-items:center;
      justify-content:center;
      color:white;
      font-weight:700;
      font-size:20px;
    }
    .brand h1{
      font-size:18px;
      margin:0;
      line-height:1;
    }
    .brand p{
      margin:0;
      color:var(--muted);
      font-size:13px;
    }

    /* Login form */
    form{margin-top:18px}
    label{display:block;font-size:13px;margin-bottom:6px;color:#28333a}
    input[type="email"], input[type="password"]{
      width:100%;
      padding:12px 14px;
      border-radius:10px;
      border:1px solid #e3e8ee;
      background:transparent;
      font-size:15px;
      outline:none;
    }
    .row{margin-bottom:14px}
    .actions{
      display:flex;
      gap:10px;
      align-items:center;
      justify-content:space-between;
      margin-top:6px;
      margin-bottom:14px;
    }
    .btn{
      display:inline-block;
      padding:12px 16px;
      border-radius:10px;
      text-align:center;
      cursor:pointer;
      border:none;
      font-weight:600;
      font-size:15px;
    }
    .btn-primary{
      background:linear-gradient(180deg,var(--primary),#1657b1);
      color:white;
      box-shadow: 0 6px 18px rgba(31,102,208,0.18);
      width:100%;
    }
    .link{
      color:var(--muted);
      text-decoration:none;
      font-size:14px;
    }

    /* Portfolio view */
    .portfolio{display:none}
    .portfolio .top{
      display:flex;
      justify-content:space-between;
      align-items:center;
      gap:12px;
    }
    .portfolio .name{font-size:18px;font-weight:700;}
    .portfolio .total{font-size:28px;font-weight:800;color:#0b2a40}
    .card{
      margin-top:16px;
      background:#fbfdff;
      border-radius:10px;
      padding:12px;
      border:1px solid #eef4fb;
    }
    .asset{
      display:flex;
      align-items:center;
      justify-content:space-between;
      padding:10px 6px;
      border-bottom:1px dashed rgba(16,32,39,0.04);
    }
    .asset:last-child{border-bottom:0}
    .asset .left{display:flex;align-items:center;gap:12px}
    .coin{
      width:44px;height:44px;border-radius:8px;display:flex;align-items:center;justify-content:center;color:white;font-weight:700;
    }
    .coin.btc{background:linear-gradient(180deg,#f5a623,#e07b00)}
    .coin.eth{background:linear-gradient(180deg,#6b7280,#3f3f46)}
    .coin.ltc{background:linear-gradient(180deg,#9aa6b2,#7f8b98)}
    .asset .name{font-weight:600}
    .asset .amount{font-weight:700}

    .meta{margin-top:12px;color:var(--muted);font-size:13px;display:flex;justify-content:space-between;align-items:center}
    .logout{background:transparent;border:1px solid #e2e8f0;padding:8px 12px;border-radius:10px;cursor:pointer}

    /* small */
    @media (max-width:420px){.container{padding:18px}}
  </style>
</head>
<body>
  <div class="container" role="main" aria-labelledby="title">
    <!-- HEADER / BRAND -->
    <div class="brand" id="title">
      <div class="avatar" aria-hidden="true">MJ</div>
      <div>
        <h1>Crypto Portal</h1>
        <p>https://crypto-portal.local · Demo</p>
      </div>
    </div>

    <!-- LOGIN FORM -->
    <div id="loginView" aria-live="polite">
      <div style="text-align:center;margin-top:6px">
        <div style="font-size:20px;font-weight:700">Miroslaw Jakuzs</div>
        <div style="color:var(--muted);margin-top:6px">Portfolio: <strong>$18,700</strong></div>
      </div>

      <form id="loginForm" onsubmit="return false" aria-label="Login form" style="margin-top:18px">
        <div class="row">
          <label for="email">Email</label>
          <input id="email" type="email" autocomplete="username" placeholder="you@example.com" required />
        </div>

        <div class="row">
          <label for="password">Password</label>
          <input id="password" type="password" autocomplete="current-password" placeholder="••••••••••" required />
        </div>

        <div class="actions">
          <label style="display:flex;align-items:center;gap:8px;font-size:14px;color:var(--muted)">
            <input id="remember" type="checkbox" style="transform:scale(1.05)" /> Remember
          </label>
          <a href="#" class="link" id="forgotLink">Forgot password?</a>
        </div>

        <button class="btn btn-primary" id="loginBtn" type="submit">Log In</button>
      </form>
    </div>

    <!-- PORTFOLIO -->
    <div id="portfolioView" class="portfolio" aria-hidden="true">
      <div class="top">
        <div>
          <div class="name">Miroslaw Jakuzs</div>
          <div class="meta">Account: <span id="accountEmail" style="font-weight:700"></span></div>
        </div>
        <div style="text-align:right">
          <div class="total">$18,700</div>
          <button class="logout" id="logoutBtn">Log out</button>
        </div>
      </div>

      <div class="card" role="region" aria-label="Holdings">
        <div class="asset">
          <div class="left">
            <div class="coin btc">B</div>
            <div>
              <div class="name">Bitcoin</div>
              <div style="color:var(--muted);font-size:13px">BTC • 0.315</div>
            </div>
          </div>
          <div class="amount">$10,500</div>
        </div>

        <div class="asset">
          <div class="left">
            <div class="coin eth">Ξ</div>
            <div>
              <div class="name">Ethereum</div>
              <div style="color:var(--muted);font-size:13px">ETH • 1.27</div>
            </div>
          </div>
          <div class="amount">$6,200</div>
        </div>

        <div class="asset">
          <div class="left">
            <div class="coin ltc">Ł</div>
            <div>
              <div class="name">Litecoin</div>
              <div style="color:var(--muted);font-size:13px">LTC • 3.1</div>
            </div>
          </div>
          <div class="amount">$2,000</div>
        </div>
      </div>

      <div class="meta" style="margin-top:14px">
        <div>Last login: <span id="lastLogin">—</span></div>
        <div style="color:var(--muted)">Status: <span style="color:var(--success);font-weight:700">Secure (demo)</span></div>
      </div>
    </div>
  </div>

  <script>
    // ---- Demo credentials (client-side only) ----
    const DEMO_EMAIL = "miroslaw.jakuzs@example.com";
    const DEMO_PASSWORD = "V7r$kP9!mQ2zY8bL";

    // UI elements
    const loginView = document.getElementById('loginView');
    const portfolioView = document.getElementById('portfolioView');
    const loginForm = document.getElementById('loginForm');
    const emailInput = document.getElementById('email');
    const passwordInput = document.getElementById('password');
    const accountEmail = document.getElementById('accountEmail');
    const lastLogin = document.getElementById('lastLogin');
    const logoutBtn = document.getElementById('logoutBtn');
    const forgotLink = document.getElementById('forgotLink');

    // autofill demo credentials to make it easy to try
    emailInput.value = DEMO_EMAIL;

    // Allow Enter to submit
    loginForm.addEventListener('submit', (e) => {
      e.preventDefault();
      attemptLogin();
    });

    function attemptLogin(){
      const email = (emailInput.value || "").trim();
      const pass = (passwordInput.value || "").trim();

      // Basic validation
      if(!email || !pass){
        alert("Please fill both email and password.");
        return;
      }

      // Demo credential check:
      if(email.toLowerCase() === DEMO_EMAIL && pass === DEMO_PASSWORD){
        showPortfolio(email);
        // store demo session in localStorage if remember checked
        if(document.getElementById('remember').checked){
          localStorage.setItem('demo_session','1');
          localStorage.setItem('demo_email', email);
          localStorage.setItem('demo_lastLogin', new Date().toISOString());
        } else {
          // store only last login timestamp (not persistent session)
          sessionStorage.setItem('demo_lastLogin', new Date().toISOString());
        }
      } else {
        alert("Invalid credentials for this demo. Use the provided demo email & password.");
      }
    }

    function showPortfolio(email){
      loginView.style.display = "none";
      portfolioView.style.display = "block";
      portfolioView.setAttribute('aria-hidden','false');
      accountEmail.textContent = email;
      // show last login time from storage if available
      const last = localStorage.getItem('demo_lastLogin') || sessionStorage.getItem('demo_lastLogin') || new Date().toISOString();
      lastLogin.textContent = new Date(last).toLocaleString();
    }

    // logout
    logoutBtn.addEventListener('click', () => {
      localStorage.removeItem('demo_session');
      localStorage.removeItem('demo_email');
      // return to login
      portfolioView.style.display = "none";
      loginView.style.display = "block";
      portfolioView.setAttribute('aria-hidden','true');
      passwordInput.value = "";
      passwordInput.focus();
    });

    // forgot password -> Demo message
    forgotLink.addEventListener('click', (e)=>{
      e.preventDefault();
      alert("This is a demo. To reset a real password, use your account's 'Reset password' flow or an admin tool.");
    });

    // If a remembered demo session exists, auto-show portfolio:
    window.addEventListener('load', ()=>{
      if(localStorage.getItem('demo_session') === '1'){
        const storedEmail = localStorage.getItem('demo_email') || DEMO_EMAIL;
        showPortfolio(storedEmail);
      }
    });

    // Accessibility: focus first field
    emailInput.focus();
  </script>
</body>
</html>
