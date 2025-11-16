# wheel1
عجلة حظ تفاعلية
<!DOCTYPE html>
<html lang="ar">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>العجلة التفاعلية - النظام المتكامل</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            text-align: center;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            margin: 0;
            padding: 20px;
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
        }
        
        .container {
            background: white;
            border-radius: 25px;
            padding: 40px;
            box-shadow: 0 15px 40px rgba(0,0,0,0.3);
            max-width: 1200px;
            width: 95%;
            margin: 0 auto;
            position: relative;
            overflow: hidden;
        }
        
        .container::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 8px;
            background: linear-gradient(90deg, #ff6b6b, #ffa500, #ffe066, #98d8aa, #74b9ff, #a29bfe);
        }
        
        .creator-signature {
            position: absolute;
            top: 20px;
            left: 20px;
            background: linear-gradient(135deg, #2c3e50, #34495e);
            color: white;
            padding: 15px 25px;
            border-radius: 15px;
            font-size: 1.3em;
            font-weight: bold;
            box-shadow: 0 5px 15px rgba(0,0,0,0.2);
            z-index: 100;
            border: 2px solid #fff;
            animation: glow 2s ease-in-out infinite alternate;
        }
        
        @keyframes glow {
            from {
                box-shadow: 0 0 10px #fff, 0 0 20px #fff, 0 0 30px #3498db, 0 0 40px #3498db;
            }
            to {
                box-shadow: 0 0 15px #fff, 0 0 25px #fff, 0 0 35px #2980b9, 0 0 45px #2980b9;
            }
        }
        
        .creator-signature::before {
            content: '⚡';
            margin-left: 10px;
            font-size: 1.2em;
        }
        
        .creator-signature::after {
            content: '⚡';
            margin-right: 10px;
            font-size: 1.2em;
        }
        
        h1 {
            color: #2c3e50;
            margin-bottom: 20px;
            font-size: 2.2em;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.1);
            margin-top: 20px;
        }
        
        .subtitle {
            color: #7f8c8d;
            margin-bottom: 30px;
            font-size: 1.1em;
        }
        
        .admin-badge {
            background: linear-gradient(135deg, #e74c3c, #c0392b);
            color: white;
            padding: 8px 20px;
            border-radius: 20px;
            font-size: 0.9em;
            font-weight: bold;
            display: inline-block;
            margin-bottom: 20px;
            box-shadow: 0 4px 15px rgba(231, 76, 60, 0.3);
        }
        
        .layout {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 30px;
            margin-top: 30px;
        }
        
        .wheel-section, .results-section {
            background: #f8f9fa;
            padding: 25px;
            border-radius: 20px;
            border: 2px solid #e9ecef;
        }
        
        .device-info {
            background: white;
            padding: 15px;
            border-radius: 15px;
            margin-bottom: 20px;
            border: 2px solid #e9ecef;
        }
        
        .device-id {
            font-family: monospace;
            background: #2c3e50;
            color: white;
            padding: 8px 15px;
            border-radius: 10px;
            margin: 10px 0;
            display: inline-block;
            font-size: 0.9em;
        }
        
        .features {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 15px;
            margin-bottom: 30px;
        }
        
        .feature {
            background: white;
            padding: 12px 18px;
            border-radius: 25px;
            font-size: 0.9em;
            color: #495057;
            border: 2px solid #e9ecef;
            display: flex;
            align-items: center;
            gap: 8px;
        }
        
        .feature svg {
            width: 16px;
            height: 16px;
            fill: #4CAF50;
        }
        
        .wheel-container {
            position: relative;
            width: 300px;
            height: 300px;
            margin: 0 auto 30px;
        }
        
        #wheel {
            width: 100%;
            height: 100%;
            border-radius: 50%;
            position: relative;
            transition: transform 3s cubic-bezier(0.2, 0.8, 0.3, 1);
            transform: rotate(0deg);
            border: 8px solid #2c3e50;
            box-shadow: 0 0 30px rgba(0,0,0,0.2);
        }
        
        .pointer {
            position: absolute;
            top: -20px;
            left: 50%;
            transform: translateX(-50%);
            width: 35px;
            height: 45px;
            background: #e74c3c;
            clip-path: polygon(50% 0%, 0% 100%, 100% 100%);
            z-index: 10;
            filter: drop-shadow(0 4px 8px rgba(0,0,0,0.3));
        }
        
        .buttons {
            display: flex;
            justify-content: center;
            gap: 15px;
            margin: 20px 0;
        }
        
        button {
            color: white;
            border: none;
            padding: 15px 30px;
            font-size: 1.1em;
            border-radius: 50px;
            cursor: pointer;
            transition: all 0.3s ease;
            font-weight: bold;
        }
        
        #spinBtn {
            background: linear-gradient(135deg, #4CAF50, #45a049);
            box-shadow: 0 6px 20px rgba(76, 175, 80, 0.3);
        }
        
        #spinBtn:hover:not(:disabled) {
            background: linear-gradient(135deg, #45a049, #4CAF50);
            transform: translateY(-3px);
            box-shadow: 0 8px 25px rgba(76, 175, 80, 0.4);
        }
        
        #spinBtn.used {
            background: linear-gradient(135deg, #95a5a6, #7f8c8d);
            box-shadow: none;
        }
        
        #resetBtn {
            background: linear-gradient(135deg, #3498db, #2980b9);
            box-shadow: 0 6px 20px rgba(52, 152, 219, 0.3);
        }
        
        #resetBtn:hover {
            background: linear-gradient(135deg, #2980b9, #3498db);
            transform: translateY(-3px);
            box-shadow: 0 8px 25px rgba(52, 152, 219, 0.4);
        }
        
        button:disabled {
            background: #bdc3c7;
            cursor: not-allowed;
            transform: none;
            box-shadow: none;
        }
        
        #result {
            margin-top: 20px;
            padding: 25px;
            background: linear-gradient(135deg, #f8f9fa, #e9ecef);
            border-radius: 15px;
            border: 3px dashed #dee2e6;
            min-height: 100px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.6em;
            font-weight: bold;
            position: relative;
            overflow: hidden;
        }
        
        .result-content {
            z-index: 2;
            position: relative;
        }
        
        .result-badge {
            position: absolute;
            top: 10px;
            right: 10px;
            background: #e74c3c;
            color: white;
            padding: 5px 15px;
            border-radius: 20px;
            font-size: 0.7em;
            font-weight: bold;
        }
        
        .progress {
            margin-top: 20px;
            font-size: 1.1em;
            color: #6c757d;
            font-weight: bold;
        }
        
        .progress-bar {
            width: 100%;
            height: 8px;
            background: #e9ecef;
            border-radius: 10px;
            margin-top: 10px;
            overflow: hidden;
        }
        
        .progress-fill {
            height: 100%;
            background: linear-gradient(90deg, #4CAF50, #45a049);
            transition: width 0.5s ease;
            width: 0%;
        }
        
        .results-section h3 {
            color: #2c3e50;
            margin-bottom: 20px;
            font-size: 1.5em;
        }
        
        .results-list {
            max-height: 400px;
            overflow-y: auto;
            background: white;
            border-radius: 15px;
            padding: 15px;
            border: 2px solid #e9ecef;
        }
        
        .result-item {
            background: #f8f9fa;
            padding: 15px;
            margin: 10px 0;
            border-radius: 10px;
            border-right: 5px solid #3498db;
            text-align: right;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .result-item.admin {
            border-right-color: #e74c3c;
            background: #fff5f5;
        }
        
        .device-name {
            font-weight: bold;
            color: #2c3e50;
        }
        
        .result-text {
            color: #495057;
            font-size: 1.1em;
        }
        
        .result-time {
            color: #7f8c8d;
            font-size: 0.8em;
        }
        
        .no-results {
            color: #7f8c8d;
            padding: 40px;
            font-style: italic;
        }
        
        .password-modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.7);
            z-index: 1000;
            justify-content: center;
            align-items: center;
        }
        
        .password-content {
            background: white;
            padding: 40px;
            border-radius: 20px;
            box-shadow: 0 20px 40px rgba(0,0,0,0.3);
            max-width: 400px;
            width: 90%;
            text-align: center;
        }
        
        .password-input {
            width: 100%;
            padding: 15px;
            margin: 20px 0;
            border: 2px solid #ddd;
            border-radius: 10px;
            font-size: 1.1em;
            text-align: center;
        }
        
        .password-input:focus {
            border-color: #3498db;
            outline: none;
        }
        
        .password-buttons {
            display: flex;
            gap: 15px;
            justify-content: center;
        }
        
        .password-btn {
            padding: 12px 30px;
            border: none;
            border-radius: 25px;
            cursor: pointer;
            font-size: 1em;
            font-weight: bold;
        }
        
        .confirm-btn {
            background: #4CAF50;
            color: white;
        }
        
        .cancel-btn {
            background: #e74c3c;
            color: white;
        }
        
        .error-message {
            color: #e74c3c;
            margin-top: 10px;
            font-size: 0.9em;
        }
        
        .stats {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 15px;
            margin-top: 20px;
        }
        
        .stat-item {
            background: white;
            padding: 15px;
            border-radius: 15px;
            border: 2px solid #e9ecef;
            text-align: center;
        }
        
        .stat-number {
            font-size: 1.8em;
            font-weight: bold;
            color: #2c3e50;
        }
        
        .stat-label {
            font-size: 0.9em;
            color: #7f8c8d;
            margin-top: 5px;
        }
        
        @keyframes celebrate {
            0% { transform: scale(1); }
            50% { transform: scale(1.05); }
            100% { transform: scale(1); }
        }
        
        .celebrate {
            animation: celebrate 0.6s ease-in-out 3;
        }
        
        .admin-controls {
            margin-top: 20px;
            padding: 20px;
            background: #fff5f5;
            border-radius: 15px;
            border: 2px dashed #e74c3c;
        }
        
        .footer-signature {
            margin-top: 30px;
            padding: 20px;
            background: linear-gradient(135deg, #34495e, #2c3e50);
            color: white;
            border-radius: 15px;
            font-size: 1.4em;
            font-weight: bold;
            box-shadow: 0 5px 20px rgba(0,0,0,0.2);
            border: 2px solid #fff;
        }
        
        .footer-signature::before {
            content: '🎨 ';
            font-size: 1.2em;
        }
        
        .footer-signature::after {
            content: ' 💻';
            font-size: 1.2em;
        }
    </style>
</head>
<body>
    <div class="container">
        <!-- توقيع المطور في الأعلى -->
        <div class="creator-signature">
            صنع بواسطة أحمد حاتم أسعد
        </div>
        
        <h1>🎡 النظام المتكامل للعجلة التفاعلية 🎡</h1>
        <div class="subtitle">لفة واحدة لكل جهاز + لوحة تحكم للمسؤول</div>
        
        <div class="admin-badge" id="adminBadge" style="display: none;">🔧 وضع المسؤول</div>
        
        <div class="layout">
            <div class="wheel-section">
                <div class="device-info">
                    <div>رقم الجهاز:</div>
                    <div class="device-id" id="deviceId">جاري التحميل...</div>
                    <div style="font-size: 0.9em; color: #7f8c8d;">هذا الرقم فريد لكل جهاز</div>
                </div>
                
                <div class="features">
                    <div class="feature">
                        <svg viewBox="0 0 24 24">
                            <path d="M9 16.17L4.83 12l-1.42 1.41L9 19 21 7l-1.41-1.41z"/>
                        </svg>
                        لفة واحدة لكل جهاز
                    </div>
                    <div class="feature">
                        <svg viewBox="0 0 24 24">
                            <path d="M17 3H7c-1.1 0-2 .9-2 2v16l7-3 7 3V5c0-1.1-.9-2-2-2z"/>
                        </svg>
                        متابعة النتائج
                    </div>
                </div>
                
                <div class="wheel-container">
                    <div class="pointer"></div>
                    <div id="wheel"></div>
                </div>
                
                <div class="buttons">
                    <button id="spinBtn">🎯 ادارة العجلة</button>
                    <button id="resetBtn">🔐 إعادة التعيين</button>
                </div>
                
                <div class="progress">
                    <span id="progressText">0/6 عناصر متبقية</span>
                    <div class="progress-bar">
                        <div class="progress-fill" id="progressFill"></div>
                    </div>
                </div>
                
                <div id="result">
                    <div class="result-badge">النتيجة</div>
                    <div class="result-content">اضغط على الزر لتدوير العجلة!</div>
                </div>
                
                <div class="stats">
                    <div class="stat-item">
                        <div class="stat-number" id="totalSpins">0</div>
                        <div class="stat-label">إجمالي المحاولات</div>
                    </div>
                    <div class="stat-item">
                        <div class="stat-number" id="remainingSpins">6</div>
                        <div class="stat-label">المحاولات المتبقية</div>
                    </div>
                    <div class="stat-item">
                        <div class="stat-number" id="uniqueDevices">1</div>
                        <div class="stat-label">الأجهزة الفريدة</div>
                    </div>
                </div>
            </div>
            
            <div class="results-section">
                <h3>📊 النتائج من جميع الأجهزة</h3>
                <div class="results-list" id="resultsList">
                    <div class="no-results">لا توجد نتائج حتى الآن</div>
                </div>
                
                <div class="admin-controls" id="adminControls" style="display: none;">
                    <h4>🎛️ تحكم المسؤول</h4>
                    <div class="buttons">
                        <button onclick="wheel.clearAllResults()" style="background: #e74c3c;">🗑️ مسح كل النتائج</button>
                        <button onclick="wheel.exportResults()" style="background: #27ae60;">📥 تصدير النتائج</button>
                    </div>
                </div>
            </div>
        </div>
        
        <!-- توقيع المطور في الأسفل -->
        <div class="footer-signature">
            صنع بكل فخر بواسطة أحمد حاتم أسعد
        </div>
    </div>

    <!-- نافذة إدخال كلمة السر -->
    <div class="password-modal" id="passwordModal">
        <div class="password-content">
            <h3>🔐 التحكم في النظام</h3>
            <p>أدخل كلمة السر للوصول إلى لوحة التحكم:</p>
            <input type="password" class="password-input" id="passwordInput" placeholder="أدخل كلمة السر هنا">
            <div class="error-message" id="passwordError"></div>
            <div class="password-buttons">
                <button class="password-btn confirm-btn" onclick="checkPassword()">تأكيد</button>
                <button class="password-btn cancel-btn" onclick="closePasswordModal()">إلغاء</button>
            </div>
        </div>
    </div>

    <script>
        class AdvancedWheel {
            constructor() {
                // كلمة السر للمسؤول
                this.ADMIN_PASSWORD = "122007";
                this.isAdmin = false;
                
                this.items = [
                    { text: "1. مقدمة", color: "#ff6b6b" },
                    { text: "2. مميزات", color: "#ffa500" },
                    { text: "3. عيوب", color: "#ffe066" },
                    { text: "4. أساسيات النجاح", color: "#98d8aa" },
                    { text: "5. مستقبل المجال", color: "#74b9ff" },
                    { text: "6. خاتمة", color: "#a29bfe" }
                ];
                
                // إنشاء معرف فريد للجهاز
                this.deviceId = this.generateDeviceId();
                this.usedItems = new Set();
                this.isSpinning = false;
                this.hasUsedSpin = false;
                
                this.initializeElements();
                this.setupEventListeners();
                this.loadData();
                this.updateDisplay();
                this.checkAdminStatus();
            }
            
            generateDeviceId() {
                let deviceId = localStorage.getItem('wheel_device_id');
                if (!deviceId) {
                    deviceId = 'device_' + Date.now() + '_' + Math.random().toString(36).substr(2, 9);
                    localStorage.setItem('wheel_device_id', deviceId);
                }
                return deviceId;
            }
            
            initializeElements() {
                this.wheel = document.getElementById('wheel');
                this.spinBtn = document.getElementById('spinBtn');
                this.resetBtn = document.getElementById('resetBtn');
                this.result = document.getElementById('result');
                this.progressText = document.getElementById('progressText');
                this.progressFill = document.getElementById('progressFill');
                this.deviceIdElement = document.getElementById('deviceId');
                this.passwordModal = document.getElementById('passwordModal');
                this.passwordInput = document.getElementById('passwordInput');
                this.passwordError = document.getElementById('passwordError');
                this.resultsList = document.getElementById('resultsList');
                this.adminBadge = document.getElementById('adminBadge');
                this.adminControls = document.getElementById('adminControls');
                
                // عناصر الإحصائيات
                this.totalSpinsElement = document.getElementById('totalSpins');
                this.remainingSpinsElement = document.getElementById('remainingSpins');
                this.uniqueDevicesElement = document.getElementById('uniqueDevices');
            }
            
            setupEventListeners() {
                this.spinBtn.addEventListener('click', () => {
                    if (!this.isSpinning && !this.hasUsedSpin) {
                        this.spinWheel();
                    }
                });
                
                this.resetBtn.addEventListener('click', () => {
                    this.openPasswordModal();
                });
                
                this.passwordInput.addEventListener('keypress', (e) => {
                    if (e.key === 'Enter') {
                        this.checkPassword();
                    }
                });
            }
            
            checkAdminStatus() {
                // التحقق إذا كان هذا الجهاز هو المسؤول
                const adminDevice = localStorage.getItem('wheel_admin_device');
                if (adminDevice === this.deviceId) {
                    this.activateAdminMode();
                }
            }
            
            activateAdminMode() {
                this.isAdmin = true;
                this.adminBadge.style.display = 'inline-block';
                this.adminControls.style.display = 'block';
                this.resetBtn.textContent = '🔓 الخروج من المسؤول';
                this.updateResultsList();
            }
            
            deactivateAdminMode() {
                this.isAdmin = false;
                this.adminBadge.style.display = 'none';
                this.adminControls.style.display = 'none';
                this.resetBtn.textContent = '🔐 إعادة التعيين';
                localStorage.removeItem('wheel_admin_device');
            }
            
            spinWheel() {
                if (this.hasUsedSpin) {
                    this.showUsedMessage();
                    return;
                }
                
                this.isSpinning = true;
                this.spinBtn.disabled = true;
                this.result.innerHTML = '<div class="result-content">🌀 العجلة تدور...</div>';
                
                let availableItems = this.items.map((_, index) => index)
                    .filter(index => !this.usedItems.has(index));
                
                const selectedIndex = availableItems[Math.floor(Math.random() * availableItems.length)];
                const selectedItem = this.items[selectedIndex];
                const angle = 360 / this.items.length;
                const targetAngle = 3600 + (selectedIndex * angle) + Math.random() * angle;
                
                this.wheel.style.transform = `rotate(${-targetAngle}deg)`;
                
                setTimeout(() => {
                    this.showResult(selectedIndex, selectedItem);
                }, 3000);
            }
            
            showResult(index, item) {
                this.result.innerHTML = `
                    <div class="result-badge">مختار!</div>
                    <div class="result-content" style="color: ${item.color}; font-size: 2em;">
                        ${item.text}
                    </div>
                `;
                
                this.result.classList.add('celebrate');
                setTimeout(() => this.result.classList.remove('celebrate'), 2000);
                
                this.usedItems.add(index);
                this.hasUsedSpin = true;
                
                // حفظ النتيجة لجميع الأجهزة
                this.saveResult(item.text);
                this.saveData();
                this.updateDisplay();
                
                setTimeout(() => {
                    this.isSpinning = false;
                    this.spinBtn.disabled = true;
                    this.spinBtn.classList.add('used');
                    this.spinBtn.textContent = '✅ تم استخدام اللفة';
                    this.initializeWheel();
                }, 2000);
            }
            
            saveResult(resultText) {
                const results = this.getAllResults();
                const result = {
                    deviceId: this.deviceId,
                    deviceName: this.getDeviceName(this.deviceId),
                    result: resultText,
                    timestamp: new Date().toLocaleString('ar-EG'),
                    isAdmin: this.isAdmin
                };
                
                results.push(result);
                localStorage.setItem('wheel_all_results', JSON.stringify(results));
                
                // تحديث القائمة إذا كان مسؤولاً
                if (this.isAdmin) {
                    this.updateResultsList();
                }
            }
            
            getAllResults() {
                const results = localStorage.getItem('wheel_all_results');
                return results ? JSON.parse(results) : [];
            }
            
            updateResultsList() {
                const results = this.getAllResults();
                this.resultsList.innerHTML = '';
                
                if (results.length === 0) {
                    this.resultsList.innerHTML = '<div class="no-results">لا توجد نتائج حتى الآن</div>';
                    return;
                }
                
                // عرض النتائج من الأحدث إلى الأقدم
                results.reverse().forEach(result => {
                    const resultItem = document.createElement('div');
                    resultItem.className = `result-item ${result.isAdmin ? 'admin' : ''}`;
                    resultItem.innerHTML = `
                        <div>
                            <div class="device-name">
                                ${result.deviceName} 
                                ${result.isAdmin ? '👑' : '📱'}
                            </div>
                            <div class="result-text">${result.result}</div>
                            <div class="result-time">${result.timestamp}</div>
                        </div>
                    `;
                    this.resultsList.appendChild(resultItem);
                });
            }
            
            getDeviceName(deviceId) {
                // إنشاء اسم معتمد على آخر 4 خانات من deviceId
                const shortId = deviceId.slice(-4);
                return `جهاز ${shortId}`;
            }
            
            showUsedMessage() {
                this.result.innerHTML = `
                    <div class="result-badge">⚠️</div>
                    <div class="result-content" style="color: #e74c3c;">
                        لقد استخدمت لفتك بالفعل!<br>
                        <small style="font-size: 0.7em;">لفة واحدة مسموحة لكل جهاز</small>
                    </div>
                `;
            }
            
            openPasswordModal() {
                this.passwordModal.style.display = 'flex';
                this.passwordInput.value = '';
                this.passwordError.textContent = '';
                this.passwordInput.focus();
            }
            
            closePasswordModal() {
                this.passwordModal.style.display = 'none';
                this.passwordInput.value = '';
                this.passwordError.textContent = '';
            }
            
            checkPassword() {
                const enteredPassword = this.passwordInput.value;
                
                if (enteredPassword === this.ADMIN_PASSWORD) {
                    if (this.isAdmin) {
                        this.deactivateAdminMode();
                        this.closePasswordModal();
                        this.showSuccessMessage('تم الخروج من وضع المسؤول');
                    } else {
                        // تفعيل وضع المسؤول
                        localStorage.setItem('wheel_admin_device', this.deviceId);
                        this.activateAdminMode();
                        this.closePasswordModal();
                        this.showSuccessMessage('تم تفعيل وضع المسؤول!');
                    }
                } else {
                    this.passwordError.textContent = 'كلمة السر غير صحيحة';
                    this.passwordInput.value = '';
                    this.passwordInput.focus();
                }
            }
            
            clearAllResults() {
                if (confirm('هل أنت متأكد من مسح كل النتائج؟')) {
                    localStorage.removeItem('wheel_all_results');
                    this.updateResultsList();
                    this.showSuccessMessage('تم مسح جميع النتائج');
                }
            }
            
            exportResults() {
                const results = this.getAllResults();
                const csv = this.convertToCSV(results);
                const blob = new Blob([csv], { type: 'text/csv;charset=utf-8;' });
                const link = document.createElement('a');
                const url = URL.createObjectURL(blob);
                
                link.setAttribute('href', url);
                link.setAttribute('download', 'نتائج_العجلة.csv');
                link.style.visibility = 'hidden';
                document.body.appendChild(link);
                link.click();
                document.body.removeChild(link);
                
                this.showSuccessMessage('تم تصدير النتائج بنجاح');
            }
            
            convertToCSV(results) {
                const headers = ['الجهاز', 'النتيجة', 'التاريخ', 'النوع'];
                const csvRows = [headers.join(',')];
                
                results.forEach(result => {
                    const row = [
                        result.deviceName,
                        result.result,
                        result.timestamp,
                        result.isAdmin ? 'مسؤول' : 'مستخدم'
                    ];
                    csvRows.push(row.join(','));
                });
                
                return csvRows.join('\n');
            }
            
            resetAllData() {
                this.usedItems.clear();
                this.hasUsedSpin = false;
                
                localStorage.removeItem('wheel_used_items');
                localStorage.removeItem('wheel_has_used_spin');
                localStorage.removeItem('wheel_device_id');
                
                this.deviceId = this.generateDeviceId();
                
                this.isSpinning = false;
                this.spinBtn.disabled = false;
                this.spinBtn.classList.remove('used');
                this.spinBtn.textContent = '🎯 ادارة العجلة';
                
                this.initializeWheel();
                this.updateDisplay();
                
                this.showSuccessMessage('تم إعادة التعيين بنجاح!');
            }
            
            showSuccessMessage(message) {
                this.result.innerHTML = `
                    <div class="result-badge">✅</div>
                    <div class="result-content" style="color: #4CAF50;">
                        ${message}
                    </div>
                `;
                
                setTimeout(() => {
                    if (this.hasUsedSpin) {
                        this.result.innerHTML = `
                            <div class="result-badge">النتيجة</div>
                            <div class="result-content">لقد استخدمت لفتك بالفعل</div>
                        `;
                    } else {
                        this.result.innerHTML = `
                            <div class="result-badge">النتيجة</div>
                            <div class="result-content">اضغط على الزر لتدوير العجلة!</div>
                        `;
                    }
                }, 3000);
            }
            
            initializeWheel() {
                this.wheel.innerHTML = '';
                const angle = 360 / this.items.length;
                
                this.items.forEach((item, index) => {
                    const isUsed = this.usedItems.has(index);
                    const section = document.createElement('div');
                    section.style.position = 'absolute';
                    section.style.width = '100%';
                    section.style.height = '100%';
                    section.style.transform = `rotate(${index * angle}deg)`;
                    section.style.clipPath = `polygon(50% 50%, 50% 0%, ${50 + 50 * Math.cos((angle - 90) * Math.PI / 180)}% ${50 + 50 * Math.sin((angle - 90) * Math.PI / 180)}%)`;
                    section.style.background = item.color;
                    section.style.opacity = isUsed ? '0.4' : '1';
                    
                    const text = document.createElement('div');
                    text.style.position = 'absolute';
                    text.style.left = '65%';
                    text.style.top = '15%';
                    text.style.transform = `rotate(${angle/2 + 90}deg)`;
                    text.style.fontSize = isUsed ? '14px' : '16px';
                    text.style.fontWeight = 'bold';
                    text.style.color = isUsed ? '#999' : '#2c3e50';
                    text.style.textShadow = isUsed ? 'none' : '1px 1px 2px rgba(255,255,255,0.8)';
                    text.style.whiteSpace = 'nowrap';
                    text.textContent = isUsed ? 'تم الاستخدام' : item.text.split('. ')[1];
                    
                    section.appendChild(text);
                    this.wheel.appendChild(section);
                });
            }
            
            updateDisplay() {
                const usedCount = this.usedItems.size;
                const totalCount = this.items.length;
                const percentage = (usedCount / totalCount) * 100;
                
                this.progressText.textContent = `${totalCount - usedCount}/${totalCount} عناصر متبقية`;
                this.progressFill.style.width = `${percentage}%`;
                
                this.deviceIdElement.textContent = this.deviceId.substring(0, 15) + '...';
                
                this.totalSpinsElement.textContent = this.getAllResults().length;
                this.remainingSpinsElement.textContent = totalCount - usedCount;
                this.uniqueDevicesElement.textContent = this.getUniqueDevicesCount();
                
                if (this.hasUsedSpin) {
                    this.spinBtn.disabled = true;
                    this.spinBtn.classList.add('used');
                    this.spinBtn.textContent = '✅ تم استخدام اللفة';
                }
            }
            
            getUniqueDevicesCount() {
                const results = this.getAllResults();
                const devices = new Set(results.map(result => result.deviceId));
                return devices.size;
            }
            
            saveData() {
                localStorage.setItem('wheel_used_items', JSON.stringify(Array.from(this.usedItems)));
                localStorage.setItem('wheel_has_used_spin', JSON.stringify(this.hasUsedSpin));
            }
            
            loadData() {
                const savedUsedItems = localStorage.getItem('wheel_used_items');
                const savedHasUsedSpin = localStorage.getItem('wheel_has_used_spin');
                
                if (savedUsedItems) {
                    this.usedItems = new Set(JSON.parse(savedUsedItems));
                }
                
                if (savedHasUsedSpin) {
                    this.hasUsedSpin = JSON.parse(savedHasUsedSpin);
                }
            }
        }
        
        // إنشاء كائن العجلة عند تحميل الصفحة
        let wheel;
        document.addEventListener('DOMContentLoaded', () => {
            wheel = new AdvancedWheel();
            wheel.initializeWheel();
            wheel.updateDisplay();
        });
        
        // الدوال العامة للوصول من HTML
        function checkPassword() {
            wheel.checkPassword();
        }
        
        function closePasswordModal() {
            wheel.closePasswordModal();
        }
    </script>
</body>
</html>
