# password-strength-checker
password strength checker
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CyberGuard | Password Lab</title>
    <style>
        :root {
            --primary: #00d4ff;
            --bg: #c392f3;
            --card: #151921;
            --success: #00ff88;
            --warning: #f39c12;
            --danger: #ff4d4d;
        }

        body {
            background-color: var(--bg);
            color: #e0e0e0;
            font-family: 'Segoe UI', Roboto, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            margin: 0;
            padding: 20px;
        }

        .dashboard {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 30px;
            max-width: 900px;
            width: 100%;
        }

        .card {
            background: var(--card);
            padding: 30px;
            border-radius: 20px;
            border: 1px solid #222;
            box-shadow: 0 10px 30px rgba(0,0,0,0.5);
        }

        h2 { color: var(--primary); margin-top: 0; font-size: 1.5rem; }

        /* Input Styling */
        .input-wrapper { position: relative; margin: 20px 0; }
        input {
            width: 100%;
            padding: 15px;
            background: #0d1117;
            border: 1px solid #333;
            border-radius: 10px;
            color: white;
            font-size: 1rem;
            box-sizing: border-box;
            outline: none;
            transition: 0.3s;
        }
        input:focus { border-color: var(--primary); box-shadow: 0 0 10px rgba(0, 212, 255, 0.2); }

        /* Strength Meter */
        .meter-box { height: 10px; background: #222; border-radius: 5px; overflow: hidden; margin-bottom: 10px; }
        .meter-fill { height: 100%; width: 0%; transition: 0.5s ease; }

        /* Info Side */
        .info-side { display: flex; flex-direction: column; gap: 15px; }
        .tip-box {
            background: rgba(0, 212, 255, 0.05);
            padding: 15px;
            border-left: 4px solid var(--primary);
            border-radius: 5px;
            font-size: 0.9rem;
            line-height: 1.5;
        }

        .security-badge {
            display: inline-block;
            padding: 5px 12px;
            border-radius: 20px;
            font-size: 0.75rem;
            font-weight: bold;
            margin-bottom: 10px;
        }

        @media (max-width: 768px) { .dashboard { grid-template-columns: 1fr; } }
    </style>
</head>
<body>

<div class="dashboard">
    <div class="card">
        <h2>Password strength  checker🛡️</h2>
        <p style="font-size: 0.9rem; color: #888;">Enter a password to analyze its hack-resistance.</p>
        
        <div class="input-wrapper">
            <input type="password" id="passInput" placeholder="Analyze your password...">
        </div>

        <div id="badge" class="security-badge" style="background: #333;">AWAITING INPUT</div>
        
        <div class="meter-box">
            <div id="meterFill" class="meter-fill"></div>
        </div>

        <div id="stats" style="font-size: 0.85rem; margin-top: 15px;">
            <div>Time to crack: <span id="crackTime" style="color: var(--primary);">0 seconds</span></div>
        </div>
    </div>

    <div class="card info-side">
        <h2>Security Intelligence 🧠</h2>
        <div id="dynamicTip" class="tip-box">
            <b>Did you know?</b> Most hackers use "Brute Force" attacks. A 12-character password is 10,000x harder to crack than an 8-character one.
        </div>
        <div class="tip-box" style="border-color: var(--success);">
            <b>Pro Tip:</b> Use a <i>Passphrase</i> (e.g., Blue-Elephant-Run-Fast!) instead of a complex but short password.
        </div>
    </div>
</div>

<script>
    const input = document.getElementById('passInput');
    const meter = document.getElementById('meterFill');
    const badge = document.getElementById('badge');
    const crackTime = document.getElementById('crackTime');
    const tip = document.getElementById('dynamicTip');

    input.addEventListener('input', () => {
        const val = input.value;
        let score = 0;

        // Logic
        if (val.length >= 8) score++;
        if (/[A-Z]/.test(val) && /[a-z]/.test(val)) score++;
        if (/[0-9]/.test(val)) score++;
        if (/[^A-Za-z0-9]/.test(val)) score++;
        if (val.length >= 12) score++;

        // Visual Updates
        const colors = [ '#333', '#ff4d4d', '#f39c12', '#f1c40f', '#00ff88', '#00d4ff'];
        const labels = ['EMPTY', 'CRITICAL', 'WEAK', 'DECENT', 'STRONG', 'FORTRESS'];
        const times = ['0s', 'Seconds', 'Minutes', 'Hours', 'Years', 'Centuries'];
        
        const currentScore = Math.min(score, 5);
        meter.style.width = (currentScore * 20) + '%';
        meter.style.background = colors[currentScore];
        badge.style.background = colors[currentScore];
        badge.innerText = labels[currentScore];
        crackTime.innerText = times[currentScore];

        // Dynamic Security Info
        if(val.length < 6) {
            tip.innerHTML = "<b>Security Risk:</b> Short passwords can be cracked in milliseconds using simple database leaks.";
        } else if (!/[^A-Za-z0-9]/.test(val)) {
            tip.innerHTML = "<b>Intelligence:</b> Adding a single special character (!, @, #) increases the entropy of your password significantly.";
        } else {
            tip.innerHTML = "<b>Good Practice:</b> Your password has high entropy. Ensure you don't use the same password on multiple websites!";
        }
    });
</script>

</body>
</html>
