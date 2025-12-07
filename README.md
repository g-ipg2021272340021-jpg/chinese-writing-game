# chinese-writing-game
<!DOCTYPE html>
<html>
<head>
    <title>生成华语写作游戏ZIP包</title>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jszip/3.10.1/jszip.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/FileSaver.js/2.0.5/FileSaver.min.js"></script>
    <style>
        body { font-family: Arial; padding: 40px; text-align: center; }
        button { padding: 15px 30px; font-size: 18px; background: #4ECDC4; color: white; border: none; border-radius: 10px; cursor: pointer; }
        .loading { display: none; color: #666; margin-top: 20px; }
    </style>
</head>
<body>
    <h1>📦 华语写作游戏 - 一键生成器</h1>
    <p>点击按钮生成完整的游戏文件包</p>
    
    <button onclick="generateZip()">生成ZIP文件</button>
    <div id="loading" class="loading">正在生成文件，请稍候...</div>
    
    <div style="margin-top: 40px; text-align: left; max-width: 600px; margin-left: auto; margin-right: auto;">
        <h3>使用说明：</h3>
        <ol>
            <li>点击上面的"生成ZIP文件"按钮</li>
            <li>浏览器会下载一个ZIP文件：<strong>chinese-writing-game.zip</strong></li>
            <li>下载后，右键点击ZIP文件 → "解压到当前文件夹"</li>
            <li>打开解压后的文件夹</li>
            <li>双击 <strong>index.html</strong> 开始游戏！</li>
        </ol>
    </div>

    <script>
        // 完整的文件内容
        const files = {
            // 1. 主页面
            "index.html": `<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>华语写作探险岛 - 三年级华语游戏</title>
    <link rel="stylesheet" href="styles.css">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        .game-container { display: none; }
        .welcome-section { animation: fadeIn 0.8s ease-out; }
        @keyframes fadeIn { from { opacity: 0; transform: translateY(20px); } to { opacity: 1; transform: translateY(0); } }
    </style>
</head>
<body>
    <nav class="navbar">
        <div class="nav-container">
            <div class="nav-brand">
                <i class="fas fa-map-marked-alt"></i>
                <h1>华语写作探险岛</h1>
                <span class="nav-subtitle">三年级华语学习游戏</span>
            </div>
            <div class="nav-links">
                <a href="teacher.html" class="teacher-link"><i class="fas fa-chalkboard-teacher"></i> 教师入口</a>
            </div>
        </div>
    </nav>

    <div class="container">
        <!-- 欢迎页面 -->
        <section class="welcome-section" id="welcomeSection">
            <div class="welcome-card">
                <div class="welcome-header">
                    <h2><i class="fas fa-graduation-cap"></i> 欢迎来到华语写作探险岛！</h2>
                    <p class="subtitle">通过游戏学习华语写作，快乐又有趣！</p>
                </div>
                
                <div class="student-login">
                    <h3><i class="fas fa-user-circle"></i> 学生登录</h3>
                    <div class="input-group">
                        <input type="text" id="studentName" placeholder="请输入你的名字" class="input-field">
                        <select id="studentClass" class="select-field">
                            <option value="">选择班级</option>
                            <option value="3A">三年级A班</option>
                            <option value="3B">三年级B班</option>
                            <option value="3C">三年级C班</option>
                        </select>
                        <button id="loginBtn" class="btn-primary"><i class="fas fa-sign-in-alt"></i> 开始学习</button>
                    </div>
                    <div id="loginMessage" class="message"></div>
                </div>
                
                <div class="welcome-features">
                    <div class="feature">
                        <i class="fas fa-gamepad"></i>
                        <h4>游戏化学习</h4>
                        <p>通过有趣的游戏学习华语写作</p>
                    </div>
                    <div class="feature">
                        <i class="fas fa-hands-helping"></i>
                        <h4>双语支持</h4>
                        <p>为马来同学提供翻译帮助</p>
                    </div>
                    <div class="feature">
                        <i class="fas fa-trophy"></i>
                        <h4>成就系统</h4>
                        <p>完成任务获得奖励</p>
                    </div>
                    <div class="feature">
                        <i class="fas fa-users"></i>
                        <h4>合作学习</h4>
                        <p>可以和同学一起完成挑战</p>
                    </div>
                </div>
            </div>
        </section>

        <!-- 游戏页面 -->
        <section class="game-section" id="gameSection">
            <div class="section-header">
                <h2><i class="fas fa-map"></i> 探险地图</h2>
                <p>完成所有关卡，成为华语写作小能手！</p>
                <div class="student-info-display">
                    欢迎，<span id="displayName"></span> | 班级：<span id="displayClass"></span>
                    <button id="logoutBtn" class="btn-small"><i class="fas fa-sign-out-alt"></i> 退出</button>
                </div>
            </div>

            <div class="islands-container">
                <!-- 第一关 -->
                <div class="island-card">
                    <div class="island-icon" style="background: linear-gradient(135deg, #FF9E6D 0%, #FF6B6B 100%);">
                        <span class="level-badge">1</span>
                        <i class="fas fa-gem"></i>
                    </div>
                    <div class="island-content">
                        <h3>词语收集岛</h3>
                        <p>收集20个华语词语，每个词语都有拼音和马来文翻译</p>
                        <div class="island-stats">
                            <span class="stat"><i class="fas fa-words"></i> 20个词语</span>
                            <span class="stat"><i class="fas fa-clock"></i> 15分钟</span>
                        </div>
                        <a href="vocab.html" class="btn-island"><i class="fas fa-play-circle"></i> 开始游戏</a>
                    </div>
                </div>

                <!-- 第二关 -->
                <div class="island-card">
                    <div class="island-icon" style="background: linear-gradient(135deg, #4ECDC4 0%, #44A08D 100%);">
                        <span class="level-badge">2</span>
                        <i class="fas fa-puzzle-piece"></i>
                    </div>
                    <div class="island-content">
                        <h3>句子建造厂</h3>
                        <p>用收集的词语建造完整句子，学习句子结构</p>
                        <div class="island-stats">
                            <span class="stat"><i class="fas fa-sentence"></i> 10个句子</span>
                            <span class="stat"><i class="fas fa-clock"></i> 20分钟</span>
                        </div>
                        <a href="sentence.html" class="btn-island"><i class="fas fa-play-circle"></i> 开始游戏</a>
                    </div>
                </div>

                <!-- 第三关 -->
                <div class="island-card">
                    <div class="island-icon" style="background: linear-gradient(135deg, #FFD166 0%, #FFB347 100%);">
                        <span class="level-badge">3</span>
                        <i class="fas fa-shapes"></i>
                    </div>
                    <div class="island-content">
                        <h3>故事拼图城</h3>
                        <p>将句子组成完整的故事，学习故事结构</p>
                        <div class="island-stats">
                            <span class="stat"><i class="fas fa-story"></i> 3个故事</span>
                            <span class="stat"><i class="fas fa-clock"></i> 25分钟</span>
                        </div>
                        <a href="story.html" class="btn-island"><i class="fas fa-play-circle"></i> 开始游戏</a>
                    </div>
                </div>

                <!-- 第四关 -->
                <div class="island-card">
                    <div class="island-icon" style="background: linear-gradient(135deg, #9D4EDD 0%, #7B2CBF 100%);">
                        <span class="level-badge">4</span>
                        <i class="fas fa-pen-fancy"></i>
                    </div>
                    <div class="island-content">
                        <h3>我的故事屋</h3>
                        <p>创作自己的华语故事，可以保存和分享</p>
                        <div class="island-stats">
                            <span class="stat"><i class="fas fa-book"></i> 1个故事</span>
                            <span class="stat"><i class="fas fa-clock"></i> 30分钟</span>
                        </div>
                        <a href="write.html" class="btn-island"><i class="fas fa-play-circle"></i> 开始游戏</a>
                    </div>
                </div>
            </div>
        </section>
    </div>

    <script>
        document.addEventListener('DOMContentLoaded', function() {
            const welcomeSection = document.getElementById('welcomeSection');
            const gameSection = document.getElementById('gameSection');
            const loginBtn = document.getElementById('loginBtn');
            const logoutBtn = document.getElementById('logoutBtn');
            
            // 检查是否有保存的登录信息
            const savedName = localStorage.getItem('studentName');
            const savedClass = localStorage.getItem('studentClass');
            
            if (savedName && savedClass) {
                // 自动登录
                welcomeSection.style.display = 'none';
                gameSection.style.display = 'block';
                document.getElementById('displayName').textContent = savedName;
                document.getElementById('displayClass').textContent = savedClass;
            }
            
            // 登录功能
            loginBtn.addEventListener('click', function() {
                const name = document.getElementById('studentName').value;
                const className = document.getElementById('studentClass').value;
                
                if (name && className) {
                    // 保存到本地存储
                    localStorage.setItem('studentName', name);
                    localStorage.setItem('studentClass', className);
                    
                    // 切换到游戏页面
                    welcomeSection.style.display = 'none';
                    gameSection.style.display = 'block';
                    document.getElementById('displayName').textContent = name;
                    document.getElementById('displayClass').textContent = className;
                } else {
                    document.getElementById('loginMessage').textContent = '请输入名字和选择班级';
                    document.getElementById('loginMessage').className = 'message error';
                }
            });
            
            // 退出功能
            logoutBtn.addEventListener('click', function() {
                if (confirm('确定要退出吗？')) {
                    localStorage.removeItem('studentName');
                    localStorage.removeItem('studentClass');
                    location.reload();
                }
            });
        });
    </script>
</body>
</html>`,

            // 2. 样式文件
            "styles.css": `* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: 'Segoe UI', 'Microsoft YaHei', sans-serif;
    background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
    color: #333;
    line-height: 1.6;
    min-height: 100vh;
}

.container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 20px;
}

/* 导航栏 */
.navbar {
    background: linear-gradient(135deg, #4ECDC4 0%, #44A08D 100%);
    color: white;
    padding: 15px 0;
    box-shadow: 0 4px 12px rgba(0,0,0,0.1);
}

.nav-container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 20px;
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.nav-brand {
    display: flex;
    align-items: center;
    gap: 15px;
}

.nav-brand h1 {
    font-size: 24px;
    font-weight: 600;
}

.nav-subtitle {
    font-size: 14px;
    opacity: 0.9;
    background: rgba(255,255,255,0.2);
    padding: 4px 10px;
    border-radius: 12px;
}

.teacher-link {
    background: rgba(255,255,255,0.2);
    color: white;
    padding: 8px 15px;
    border-radius: 20px;
    text-decoration: none;
    display: flex;
    align-items: center;
    gap: 8px;
    transition: background 0.3s;
}

.teacher-link:hover {
    background: rgba(255,255,255,0.3);
}

/* 欢迎卡片 */
.welcome-card {
    background: white;
    border-radius: 20px;
    padding: 40px;
    box-shadow: 0 10px 30px rgba(0,0,0,0.1);
    margin-bottom: 30px;
}

.welcome-header {
    text-align: center;
    margin-bottom: 30px;
}

.welcome-header h2 {
    color: #2c3e50;
    font-size: 32px;
    margin-bottom: 10px;
}

.subtitle {
    color: #7f8c8d;
    font-size: 18px;
}

.student-login {
    background: #f8f9fa;
    border-radius: 15px;
    padding: 25px;
    margin-bottom: 30px;
}

.student-login h3 {
    color: #4ECDC4;
    margin-bottom: 20px;
    display: flex;
    align-items: center;
    gap: 10px;
}

.input-group {
    display: flex;
    gap: 15px;
    flex-wrap: wrap;
    align-items: center;
}

.input-field, .select-field {
    flex: 1;
    min-width: 200px;
    padding: 12px 20px;
    border: 2px solid #e0e0e0;
    border-radius: 10px;
    font-size: 16px;
}

.input-field:focus, .select-field:focus {
    border-color: #4ECDC4;
    outline: none;
}

.btn-primary {
    background: linear-gradient(135deg, #4ECDC4 0%, #44A08D 100%);
    color: white;
    border: none;
    padding: 12px 30px;
    border-radius: 10px;
    font-size: 16px;
    font-weight: 600;
    cursor: pointer;
    display: flex;
    align-items: center;
    gap: 10px;
    transition: transform 0.3s;
}

.btn-primary:hover {
    transform: translateY(-2px);
}

.message {
    margin-top: 15px;
    padding: 10px;
    border-radius: 8px;
}

.message.error {
    background: #f8d7da;
    color: #721c24;
    border: 1px solid #f5c6cb;
}

/* 特性展示 */
.welcome-features {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 25px;
    margin-top: 30px;
}

.feature {
    text-align: center;
    padding: 20px;
    background: white;
    border-radius: 15px;
    box-shadow: 0 5px 15px rgba(0,0,0,0.05);
    transition: transform 0.3s;
}

.feature:hover {
    transform: translateY(-5px);
}

.feature i {
    font-size: 36px;
    color: #4ECDC4;
    margin-bottom: 15px;
}

.feature h4 {
    color: #2c3e50;
    margin-bottom: 10px;
}

.feature p {
    color: #7f8c8d;
    font-size: 14px;
}

/* 游戏区域 */
.game-section {
    display: none;
}

.section-header {
    text-align: center;
    margin-bottom: 40px;
}

.section-header h2 {
    color: #2c3e50;
    font-size: 28px;
    margin-bottom: 10px;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 10px;
}

.student-info-display {
    background: white;
    display: inline-block;
    padding: 10px 25px;
    border-radius: 25px;
    margin-top: 15px;
    box-shadow: 0 4px 12px rgba(0,0,0,0.1);
    font-weight: 600;
}

.btn-small {
    background: #e74c3c;
    color: white;
    border: none;
    padding: 6px 15px;
    border-radius: 15px;
    cursor: pointer;
    font-size: 14px;
    margin-left: 10px;
    transition: background 0.3s;
}

.btn-small:hover {
    background: #c0392b;
}

/* 岛屿卡片 */
.islands-container {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 25px;
    margin-bottom: 40px;
}

.island-card {
    background: white;
    border-radius: 20px;
    overflow: hidden;
    box-shadow: 0 8px 25px rgba(0,0,0,0.1);
    transition: transform 0.3s;
}

.island-card:hover {
    transform: translateY(-10px);
}

.island-icon {
    height: 100px;
    display: flex;
    align-items: center;
    justify-content: center;
    position: relative;
}

.level-badge {
    position: absolute;
    top: -10px;
    left: -10px;
    background: #2c3e50;
    color: white;
    width: 40px;
    height: 40px;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-weight: bold;
    font-size: 18px;
    box-shadow: 0 4px 8px rgba(0,0,0,0.2);
}

.island-icon i {
    font-size: 48px;
    color: white;
    opacity: 0.9;
}

.island-content {
    padding: 25px;
}

.island-content h3 {
    color: #2c3e50;
    margin-bottom: 10px;
    font-size: 22px;
}

.island-content p {
    color: #7f8c8d;
    margin-bottom: 20px;
    font-size: 14px;
    line-height: 1.5;
}

.island-stats {
    display: flex;
    gap: 15px;
    margin-bottom: 15px;
}

.stat {
    display: flex;
    align-items: center;
    gap: 5px;
    font-size: 14px;
    color: #4ECDC4;
    font-weight: 600;
}

.stat i {
    font-size: 16px;
}

.btn-island {
    display: block;
    text-align: center;
    background: linear-gradient(135deg, #4ECDC4 0%, #44A08D 100%);
    color: white;
    text-decoration: none;
    padding: 12px 25px;
    border-radius: 10px;
    font-weight: 600;
    transition: transform 0.3s;
}

.btn-island:hover {
    transform: translateY(-2px);
}

/* 响应式设计 */
@media (max-width: 768px) {
    .nav-container {
        flex-direction: column;
        gap: 15px;
    }
    
    .input-group {
        flex-direction: column;
    }
    
    .input-field, .select-field {
        width: 100%;
    }
    
    .islands-container {
        grid-template-columns: 1fr;
    }
}`,

            // 3. 第一关 - 词语收集岛
            "vocab.html": `<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>词语收集岛 - 华语写作探险岛</title>
    <link rel="stylesheet" href="styles.css">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        .game-container {
            max-width: 1000px;
            margin: 0 auto;
            padding: 20px;
        }
        
        .game-header {
            background: linear-gradient(135deg, #FF9E6D 0%, #FF6B6B 100%);
            color: white;
            padding: 20px;
            border-radius: 20px;
            margin-bottom: 30px;
            text-align: center;
        }
        
        .back-button {
            position: absolute;
            top: 20px;
            left: 20px;
            background: white;
            color: #333;
            text-decoration: none;
            padding: 10px 20px;
            border-radius: 25px;
            display: flex;
            align-items: center;
            gap: 8px;
            font-weight: 600;
            box-shadow: 0 3px 10px rgba(0,0,0,0.1);
        }
        
        .progress-container {
            background: white;
            padding: 20px;
            border-radius: 15px;
            margin-bottom: 20px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
        }
        
        .progress-bar {
            height: 20px;
            background: #f0f0f0;
            border-radius: 10px;
            overflow: hidden;
            margin: 15px 0;
        }
        
        .progress-fill {
            height: 100%;
            background: linear-gradient(90deg, #4ECDC4, #44A08D);
            border-radius: 10px;
            transition: width 0.5s ease;
            width: 0%;
        }
        
        .word-bubble {
            display: inline-block;
            background: linear-gradient(135deg, #FF9E6D, #FF6B6B);
            color: white;
            padding: 20px 30px;
            margin: 15px;
            border-radius: 50px;
            cursor: pointer;
            font-size: 22px;
            font-weight: bold;
            transition: all 0.3s;
            animation: float 3s infinite ease-in-out;
            box-shadow: 0 5px 15px rgba(255, 107, 107, 0.3);
            border: 3px solid white;
        }
        
        @keyframes float {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-10px); }
        }
        
        .word-bubble:hover {
            transform: scale(1.1) rotate(5deg);
            box-shadow: 0 10px 20px rgba(255, 107, 107, 0.4);
        }
        
        .word-bubble.collected {
            background: linear-gradient(135deg, #4ECDC4, #44A08D);
            animation: none;
            transform: scale(0.9);
            opacity: 0.7;
            cursor: default;
        }
        
        .translation-box {
            background: white;
            padding: 25px;
            border-radius: 15px;
            margin: 25px 0;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
            text-align: center;
            min-height: 120px;
            display: flex;
            flex-direction: column;
            justify-content: center;
        }
        
        .translation-box h3 {
            color: #2c3e50;
            margin-bottom: 15px;
        }
        
        .translation-content {
            font-size: 18px;
            color: #333;
        }
        
        .chinese-word {
            font-size: 28px;
            font-weight: bold;
            color: #FF6B6B;
            margin-bottom: 10px;
        }
        
        .pinyin {
            font-size: 18px;
            color: #7f8c8d;
            margin-bottom: 10px;
        }
        
        .malay-translation {
            font-size: 18px;
            color: #4ECDC4;
            font-weight: 600;
        }
        
        .collected-words-box {
            background: #FFF9C4;
            padding: 20px;
            border-radius: 15px;
            margin: 20px 0;
        }
        
        .collected-word {
            display: inline-block;
            background: #4ECDC4;
            color: white;
            padding: 10px 20px;
            margin: 8px;
            border-radius: 25px;
            font-weight: 600;
        }
        
        .controls {
            text-align: center;
            margin-top: 30px;
        }
        
        .control-button {
            background: linear-gradient(135deg, #FFD166 0%, #FFB347 100%);
            color: #333;
            border: none;
            padding: 15px 30px;
            margin: 10px;
            border-radius: 25px;
            font-size: 16px;
            font-weight: 600;
            cursor: pointer;
            display: inline-flex;
            align-items: center;
            gap: 10px;
            transition: transform 0.3s;
        }
        
        .control-button:hover {
            transform: translateY(-3px);
        }
        
        .next-button {
            background: linear-gradient(135deg, #4ECDC4 0%, #44A08D 100%);
            color: white;
            border: none;
            padding: 15px 40px;
            margin-top: 20px;
            border-radius: 25px;
            font-size: 18px;
            font-weight: 600;
            cursor: pointer;
            display: none;
        }
        
        .word-grid {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 15px;
            margin: 30px 0;
        }
        
        .success-message {
            background: linear-gradient(135deg, #4ECDC4, #44A08D);
            color: white;
            padding: 30px;
            border-radius: 20px;
            text-align: center;
            margin: 30px 0;
            display: none;
            animation: fadeIn 0.5s ease;
        }
        
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }
        
        .star {
            color: #FFD166;
            font-size: 36px;
            margin: 0 5px;
            animation: spin 1s linear infinite;
        }
        
        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }
    </style>
</head>
<body>
    <a href="index.html" class="back-button">
        <i class="fas fa-arrow-left"></i> 返回主页
    </a>
    
    <div class="game-container">
        <div class="game-header">
            <h1><i class="fas fa-gem"></i> 第一关：词语收集岛</h1>
            <p>点击词语泡泡收集它们！每个词语都有拼音和马来文翻译</p>
        </div>
        
        <div class="progress-container">
            <h3>收集进度</h3>
            <div class="progress-bar">
                <div class="progress-fill" id="progressFill"></div>
            </div>
            <p>目标：收集 <strong>20</strong> 个华语词语</p>
            <p>已收集：<span id="collectedCount" style="font-size: 24px; color: #4ECDC4; font-weight: bold;">0</span>/20 个词语</p>
        </div>
        
        <div class="translation-box">
            <h3><i class="fas fa-language"></i> 词语翻译</h3>
            <div id="translationContent" class="translation-content">
                <p>点击一个词语泡泡查看它的翻译</p>
            </div>
        </div>
        
        <div class="collected-words-box">
            <h3><i class="fas fa-check-circle"></i> 已收集的词语：</h3>
            <div id="collectedWordsList"></div>
        </div>
        
        <div class="word-grid" id="wordGrid">
            <!-- 词语泡泡会动态生成在这里 -->
        </div>
        
        <div class="controls">
            <button class="control-button" onclick="showAllTranslations()">
                <i class="fas fa-book"></i> 查看所有翻译
            </button>
            <button class="control-button" onclick="resetGame()">
                <i class="fas fa-redo"></i> 重新开始
            </button>
            <button class="control-button" onclick="playSoundEffect()">
                <i class="fas fa-volume-up"></i> 测试音效
            </button>
        </div>
        
        <div class="success-message" id="successMessage">
            <h2><i class="fas fa-trophy"></i> 恭喜你！</h2>
            <p>你已经成功收集了20个华语词语！</p>
            <div style="margin: 20px 0;">
                <i class="fas fa-star star"></i>
                <i class="fas fa-star star"></i>
                <i class="fas fa-star star"></i>
            </div>
            <p>现在你可以前往第二关了！</p>
            <button class="next-button" onclick="goToNextLevel()">
                <i class="fas fa-arrow-right"></i> 前往第二关：句子建造厂
            </button>
        </div>
    </div>
    
    <script>
        // 词语数据库
        const wordDatabase = [
            // 基础词语
            {chinese: "开心", pinyin: "kāi xīn", malay: "gembira", category: "情绪"},
            {chinese: "伤心", pinyin: "shāng xīn", malay: "sedih", category: "情绪"},
            {chinese: "生气", pinyin: "shēng qì", malay: "marah", category: "情绪"},
            {chinese: "害怕", pinyin: "hài pà", malay: "takut", category: "情绪"},
            
            // 家庭成员
            {chinese: "爸爸", pinyin: "bà ba", malay: "ayah", category: "家庭"},
            {chinese: "妈妈", pinyin: "mā ma", malay: "ibu", category: "家庭"},
            {chinese: "哥哥", pinyin: "gē ge", malay: "abang", category: "家庭"},
            {chinese: "姐姐", pinyin: "jiě jie", malay: "kakak", category: "家庭"},
            {chinese: "弟弟", pinyin: "dì di", malay: "adik lelaki", category: "家庭"},
            {chinese: "妹妹", pinyin: "mèi mei", malay: "adik perempuan", category: "家庭"},
            
            // 学校相关
            {chinese: "学校", pinyin: "xué xiào", malay: "sekolah", category: "学校"},
            {chinese: "老师", pinyin: "lǎo shī", malay: "cikgu", category: "学校"},
            {chinese: "同学", pinyin: "tóng xué", malay: "rakan sekelas", category: "学校"},
            {chinese: "朋友", pinyin: "péng yǒu", malay: "kawan", category: "学校"},
            {chinese: "书本", pinyin: "shū běn", malay: "buku", category: "学校"},
            {chinese: "铅笔", pinyin: "qiān bǐ", malay: "pensil", category: "学校"},
            
            // 动作
            {chinese: "跑步", pinyin: "pǎo bù", malay: "berlari", category: "动作"},
            {chinese: "跳跃", pinyin: "tiào yuè", malay: "melompat", category: "动作"},
            {chinese: "唱歌", pinyin: "chàng gē", malay: "menyanyi", category: "动作"},
            {chinese: "跳舞", pinyin: "tiào wǔ", malay: "menari", category: "动作"},
            
            // 马来西亚特色
            {chinese: "马来西亚", pinyin: "mǎ lái xī yà", malay: "Malaysia", category: "国家"},
            {chinese: "谢谢", pinyin: "xiè xie", malay: "terima kasih", category: "礼貌"},
            {chinese: "对不起", pinyin: "duì bu qǐ", malay: "maaf", category: "礼貌"},
            {chinese: "请", pinyin: "qǐng", malay: "sila", category: "礼貌"},
            {chinese: "你好", pinyin: "nǐ hǎo", malay: "hello", category: "问候"},
            {chinese: "再见", pinyin: "zài jiàn", malay: "selamat tinggal", category: "问候"},
            
            // 颜色
            {chinese: "红色", pinyin: "hóng sè", malay: "merah", category: "颜色"},
            {chinese: "蓝色", pinyin: "lán sè", malay: "biru", category: "颜色"},
            {chinese: "黄色", pinyin: "huáng sè", malay: "kuning", category: "颜色"},
            {chinese: "绿色", pinyin: "lǜ sè", malay: "hijau", category: "颜色"},
            
            // 动物
            {chinese: "猫", pinyin: "māo", malay: "kucing", category: "动物"},
            {chinese: "狗", pinyin: "gǒu", malay: "anjing", category: "动物"},
            {chinese: "鸟", pinyin: "niǎo", malay: "burung", category: "动物"},
            {chinese: "鱼", pinyin: "yú", malay: "ikan", category: "动物"}
        ];
        
        let collectedWords = [];
        let totalCollected = 0;
        const target = 20;
        
        // 初始化游戏
        function initGame() {
            const wordGrid = document.getElementById('wordGrid');
            wordGrid.innerHTML = '';
            
            // 随机选择25个词语显示
            const shuffledWords = [...wordDatabase]
                .sort(() => Math.random() - 0.5)
                .slice(0, 25);
            
            shuffledWords.forEach(word => {
                const bubble = document.createElement('div');
                bubble.className = 'word-bubble';
                bubble.textContent = word.chinese;
                bubble.dataset.pinyin = word.pinyin;
                bubble.dataset.malay = word.malay;
                bubble.dataset.category = word.category;
                
                bubble.onclick = () => collectWord(word);
                
                wordGrid.appendChild(bubble);
            });
            
            // 从本地存储加载进度
            loadProgress();
        }
        
        // 收集词语
        function collectWord(word) {
            if (collectedWords.some(w => w.chinese === word.chinese)) {
                return; // 已经收集过了
            }
            
            // 添加到已收集列表
            collectedWords.push(word);
            totalCollected++;
            
            // 更新UI
            updateProgress();
            
            // 显示翻译
            showTranslation(word);
            
            // 标记为已收集
            const bubbles = document.querySelectorAll('.word-bubble');
            bubbles.forEach(bubble => {
                if (bubble.textContent === word.chinese) {
                    bubble.classList.add('collected');
                    bubble.onclick = null; // 移除点击事件
                }
            });
            
            // 播放音效
            playCollectSound();
            
            // 检查是否完成
            if (totalCollected >= target) {
                completeGame();
            }
            
            // 保存进度
            saveProgress();
        }
        
        // 显示翻译
        function showTranslation(word) {
            const content = document.getElementById('translationContent');
            content.innerHTML = `
                <div class="chinese-word">${word.chinese}</div>
                <div class="pinyin">拼音：${word.pinyin}</div>
                <div class="malay-translation">马来文：${word.malay}</div>
                <div style="margin-top: 10px; font-size: 14px; color: #95a5a6;">
                    类别：${word.category}
                </div>
            `;
        }
        
        // 显示所有翻译
        function showAllTranslations() {
            let translationText = '<h4>所有词语翻译：</h4>';
            translationText += '<div style="max-height: 300px; overflow-y: auto; text-align: left;">';
            
            // 按类别分组显示
            const categories = {};
            wordDatabase.forEach(word => {
                if (!categories[word.category]) {
                    categories[word.category] = [];
                }
                categories[word.category].push(word);
            });
            
            for (const [category, words] of Object.entries(categories)) {
                translationText += `<h5 style="color: #4ECDC4; margin-top: 15px;">${category}：</h5>`;
                words.forEach(word => {
                    const isCollected = collectedWords.some(w => w.chinese === word.chinese);
                    const checkmark = isCollected ? '✅ ' : '';
                    translationText += `
                        <div style="margin: 5px 0; padding: 5px; background: ${isCollected ? '#f0f9f8' : '#f8f9fa'}; border-radius: 5px;">
                            ${checkmark}<strong>${word.chinese}</strong> (${word.pinyin}) → ${word.malay}
                        </div>
                    `;
                });
            }
            
            translationText += '</div>';
            
            document.getElementById('translationContent').innerHTML = translationText;
        }
        
        // 更新进度
        function updateProgress() {
            const percentage = (totalCollected / target) * 100;
            document.getElementById('progressFill').style.width = percentage + '%';
            document.getElementById('collectedCount').textContent = totalCollected;
            
            // 更新已收集词语列表
            const collectedList = document.getElementById('collectedWordsList');
            collectedList.innerHTML = collectedWords
                .map(w => `<span class="collected-word">${w.chinese}</span>`)
                .join('');
        }
        
        // 完成游戏
        function completeGame() {
            const successMessage = document.getElementById('successMessage');
            successMessage.style.display = 'block';
            document.querySelector('.next-button').style.display = 'inline-block';
            
            // 播放庆祝音效
            playSuccessSound();
            
            // 保存完成状态
            localStorage.setItem('level1_completed', 'true');
        }
        
        // 播放收集音效
        function playCollectSound() {
            try {
                const audioContext = new (window.AudioContext || window.webkitAudioContext)();
                const oscillator = audioContext.createOscillator();
                const gainNode = audioContext.createGain();
                
                oscillator.connect(gainNode);
                gainNode.connect(audioContext.destination);
                
                oscillator.frequency.value = 523.25; // C5
                oscillator.type = 'sine';
                
                gainNode.gain.setValueAtTime(0.1, audioContext.currentTime);
                gainNode.gain.exponentialRampToValueAtTime(0.01, audioContext.currentTime + 0.3);
                
                oscillator.start(audioContext.currentTime);
                oscillator.stop(audioContext.currentTime + 0.3);
            } catch (e) {
                // 如果音频不支持，静默失败
            }
        }
        
        // 播放成功音效
        function playSuccessSound() {
            try {
                const audioContext = new (window.AudioContext || window.webkitAudioContext)();
                
                // 播放一个简单的旋律
                const notes = [523.25, 659.25, 783.99, 1046.50]; // C5, E5, G5, C6
                
                notes.forEach((freq, index) => {
                    setTimeout(() => {
                        const oscillator = audioContext.createOscillator();
                        const gainNode = audioContext.createGain();
                        
                        oscillator.connect(gainNode);
                        gainNode.connect(audioContext.destination);
                        
                        oscillator.frequency.value = freq;
                        oscillator.type = 'sine';
                        
                        gainNode.gain.setValueAtTime(0.1, audioContext.currentTime);
                        gainNode.gain.exponentialRampToValueAtTime(0.01, audioContext.currentTime + 0.3);
                        
                        oscillator.start(audioContext.currentTime);
                        oscillator.stop(audioContext.currentTime + 0.3);
                    }, index * 200);
                });
            } catch (e) {
                console.log('音效播放失败');
            }
        }
        
        // 测试音效
        function playSoundEffect() {
            playCollectSound();
        }
        
        // 保存进度
        function saveProgress() {
            const progress = {
                collectedWords: collectedWords.map(w => w.chinese),
                totalCollected: totalCollected,
                timestamp: new Date().toISOString()
            };
            localStorage.setItem('vocab_game_progress', JSON.stringify(progress));
        }
        
        // 加载进度
        function loadProgress() {
            const saved = localStorage.getItem('vocab_game_progress');
            if (saved) {
                try {
                    const progress = JSON.parse(saved);
                    collectedWords = [];
                    totalCollected = 0;
                    
                    // 重新收集之前收集的词语
                    progress.collectedWords.forEach(chinese => {
                        const word = wordDatabase.find(w => w.chinese === chinese);
                        if (word) {
                            collectedWords.push(word);
                            totalCollected++;
                            
                            // 标记为已收集
                            const bubbles = document.querySelectorAll('.word-bubble');
                            bubbles.forEach(bubble => {
                                if (bubble.textContent === chinese) {
                                    bubble.classList.add('collected');
                                    bubble.onclick = null;
                                }
                            });
                        }
                    });
                    
                    updateProgress();
                    
                    // 检查是否已经完成
                    if (totalCollected >= target) {
                        completeGame();
                    }
                } catch (e) {
                    console.log('加载进度失败');
                }
            }
        }
        
        // 重新开始游戏
        function resetGame() {
            if (confirm('确定要重新开始吗？这会清除你收集的所有词语。')) {
                collectedWords = [];
                totalCollected = 0;
                localStorage.removeItem('vocab_game_progress');
                initGame();
                document.getElementById('successMessage').style.display = 'none';
                document.getElementById('translationContent').innerHTML = '<p>点击一个词语泡泡查看它的翻译</p>';
            }
        }
        
        // 前往下一关
        function goToNextLevel() {
            // 标记第一关已完成
            localStorage.setItem('level1_completed', 'true');
            
            // 跳转到句子建造厂
            window.location.href = 'sentence.html';
        }
        
        // 页面加载时初始化游戏
        window.onload = function() {
            initGame();
            
            // 添加键盘快捷键支持
            document.addEventListener('keydown', function(e) {
                if (e.key === 'Escape') {
                    window.location.href = 'index.html';
                }
                if (e.key === 'r' || e.key === 'R') {
                    resetGame();
                }
                if (e.key === 'h' || e.key === 'H') {
                    showAllTranslations();
                }
            });
        };
    </script>
</body>
</html>`,

            // 4. 第二关 - 句子建造厂
            "sentence.html": `<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>句子建造厂 - 华语写作探险岛</title>
    <link rel="stylesheet" href="styles.css">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        .game-container {
            max-width: 1000px;
            margin: 0 auto;
            padding: 20px;
        }
        
        .game-header {
            background: linear-gradient(135deg, #4ECDC4 0%, #44A08D 100%);
            color: white;
            padding: 20px;
            border-radius: 20px;
            margin-bottom: 30px;
            text-align: center;
        }
        
        .back-button {
            position: absolute;
            top: 20px;
            left: 20px;
            background: white;
            color: #333;
            text-decoration: none;
            padding: 10px 20px;
            border-radius: 25px;
            display: flex;
            align-items: center;
            gap: 8px;
            font-weight: 600;
            box-shadow: 0 3px 10px rgba(0,0,0,0.1);
        }
        
        .instruction-box {
            background: #E3F2FD;
            padding: 20px;
            border-radius: 15px;
            margin-bottom: 20px;
            border-left: 5px solid #2196F3;
        }
        
        .word-bank {
            background: white;
            padding: 20px;
            border-radius: 15px;
            margin: 20px 0;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
        }
        
        .word-card {
            display: inline-block;
            background: linear-gradient(135deg, #FF9E6D, #FF6B6B);
            color: white;
            padding: 15px 25px;
            margin: 10px;
            border-radius: 10px;
            cursor: grab;
            font-size: 18px;
            font-weight: bold;
            transition: all 0.3s;
            user-select: none;
        }
        
        .word-card:hover {
            transform: translateY(-3px);
            box-shadow: 0 5px 15px rgba(255, 107, 107, 0.3);
        }
        
        .sentence-area {
            background: #FFF9C4;
            min-height: 150px;
            border: 3px dashed #FFD166;
            border-radius: 15px;
            margin: 25px 0;
            padding: 20px;
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            gap: 10px;
        }
        
        .sentence-word {
            background: #4ECDC4;
            color: white;
            padding: 12px 20px;
            border-radius: 8px;
            font-size: 18px;
            font-weight: bold;
            display: inline-block;
            animation: popIn 0.3s ease;
        }
        
        @keyframes popIn {
            from { transform: scale(0.8); opacity: 0; }
            to { transform: scale(1); opacity: 1; }
        }
        
        .sentence-word:hover {
            background: #45B7AF;
            cursor: pointer;
        }
        
        .template-box {
            background: #F3E5F5;
            padding: 20px;
            border-radius: 15px;
            margin: 20px 0;
            border-left: 5px solid #9C27B0;
        }
        
        .controls {
            text-align: center;
            margin: 30px 0;
        }
        
        .control-button {
            background: linear-gradient(135deg, #4ECDC4 0%, #44A08D 100%);
            color: white;
            border: none;
            padding: 15px 30px;
            margin: 10px;
            border-radius: 25px;
            font-size: 16px;
            font-weight: 600;
            cursor: pointer;
            display: inline-flex;
            align-items: center;
            gap: 10px;
            transition: transform 0.3s;
        }
        
        .control-button:hover {
            transform: translateY(-3px);
        }
        
        .example-box {
            background: #E8F5E9;
            padding: 20px;
            border-radius: 15px;
            margin: 20px 0;
            border-left: 5px solid #4CAF50;
        }
        
        .score-board {
            background: white;
            padding: 20px;
            border-radius: 15px;
            margin: 20px 0;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
            text-align: center;
        }
        
        .score-number {
            font-size: 36px;
            font-weight: bold;
            color: #4ECDC4;
            margin: 10px 0;
        }
        
        .success-message {
            background: linear-gradient(135deg, #4ECDC4, #44A08D);
            color: white;
            padding: 30px;
            border-radius: 20px;
            text-align: center;
            margin: 30px 0;
            display: none;
            animation: fadeIn 0.5s ease;
        }
        
        .sentence-example {
            background: white;
            padding: 15px;
            border-radius: 10px;
            margin: 10px 0;
            border-left: 4px solid #4ECDC4;
        }
        
        .empty-placeholder {
            color: #95a5a6;
            font-style: italic;
            margin: auto;
            text-align: center;
            width: 100%;
        }
    </style>
</head>
<body>
    <a href="index.html" class="back-button">
        <i class="fas fa-arrow-left"></i> 返回主页
    </a>
    
    <div class="game-container">
        <div class="game-header">
            <h1><i class="fas fa-puzzle-piece"></i> 第二关：句子建造厂</h1>
            <p>用词语卡片建造完整的华语句子！</p>
        </div>
        
        <div class="instruction-box">
            <h3><i class="fas fa-info-circle"></i> 游戏说明：</h3>
            <p>1. 从下面的词语银行拖动词语卡片到句子区域</p>
            <p>2. 按照正确的顺序排列词语，组成完整的句子</p>
            <p>3. 点击句子区域中的词语可以移除它</p>
            <p>4. 点击"检查句子"按钮看看你的句子是否正确</p>
            <p>5. 目标是完成10个正确的句子！</p>
        </div>
        
        <div class="score-board">
            <h3>进度</h3>
            <div class="score-number" id="score">0</div>
            <p>已完成：<span id="completedCount">0</span>/10 个句子</p>
        </div>
        
        <div class="template-box">
            <h3><i class="fas fa-lightbulb"></i> 句子模板：</h3>
            <p id="currentTemplate">把词语拖到下面建造句子...</p>
        </div>
        
        <div class="word-bank">
            <h3><i class="fas fa-th-large"></i> 词语银行：</h3>
            <div id="wordBank">
                <!-- 词语卡片会在这里动态生成 -->
            </div>
        </div>
        
        <div class="sentence-area" id="sentenceArea">
            <div class="empty-placeholder">把词语卡片拖到这里建造句子...</div>
        </div>
        
        <div class="controls">
            <button class="control-button" onclick="checkSentence()">
                <i class="fas fa-check-circle"></i> 检查句子
            </button>
            <button class="control-button" onclick="clearSentence()">
                <i class="fas fa-trash-alt"></i> 清除句子
            </button>
            <button class="control-button" onclick="showExample()">
                <i class="fas fa-eye"></i> 查看例子
            </button>
            <button class="control-button" onclick="newSentence()">
                <i class="fas fa-redo"></i> 新的句子
            </button>
        </div>
        
        <div class="example-box" id="exampleBox" style="display: none;">
            <h3><i class="fas fa-graduation-cap"></i> 句子例子：</h3>
            <div id="examplesList"></div>
        </div>
        
        <div class="success-message" id="successMessage">
            <h2><i class="fas fa-trophy"></i> 恭喜你！</h2>
            <p>你已经成功完成了10个句子！</p>
            <p style="font-size: 24px; margin: 20px 0;">🎉 🎊 🎈</p>
            <p>现在你可以前往第三关了！</p>
            <button class="control-button" onclick="goToNextLevel()" style="margin-top: 20px;">
                <i class="fas fa-arrow-right"></i> 前往第三关：故事拼图城
            </button>
        </div>
    </div>
    
    <script>
        // 句子数据库
        const sentenceDatabase = [
            {
                id: 1,
                words: ["我", "爱", "我的", "家庭"],
                correct: "我爱我的家庭。",
                translation: "Saya sayang keluarga saya.",
                wordsBank: ["我", "爱", "喜欢", "我的", "家庭", "学校", "朋友", "爸爸", "妈妈"]
            },
            {
                id: 2,
                words: ["今天", "天气", "很", "好"],
                correct: "今天天气很好。",
                translation: "Cuaca hari ini sangat baik.",
                wordsBank: ["今天", "昨天", "明天", "天气", "很", "好", "热", "冷", "下雨"]
            },
            {
                id: 3,
                words: ["妈妈", "煮", "好吃", "的", "饭"],
                correct: "妈妈煮好吃的饭。",
                translation: "Ibu memasak nasi yang sedap.",
                wordsBank: ["妈妈", "爸爸", "煮", "吃", "好吃", "的", "饭", "面", "菜"]
            },
            {
                id: 4,
                words: ["我", "和", "朋友", "一起", "玩"],
                correct: "我和朋友一起玩。",
                translation: "Saya bermain bersama kawan.",
                wordsBank: ["我", "你", "他", "和", "朋友", "一起", "玩", "学习", "跑步"]
            },
            {
                id: 5,
                words: ["学校", "里", "有", "很多", "学生"],
                correct: "学校里有很多学生。",
                translation: "Ada banyak pelajar di sekolah.",
                wordsBank: ["学校", "家", "里", "有", "很多", "学生", "老师", "书", "桌子"]
            },
            {
                id: 6,
                words: ["我", "喜欢", "看", "书"],
                correct: "我喜欢看书。",
                translation: "Saya suka membaca buku.",
                wordsBank: ["我", "喜欢", "爱", "看", "读", "书", "电视", "电影", "故事"]
            },
            {
                id: 7,
                words: ["弟弟", "在", "房间", "睡觉"],
                correct: "弟弟在房间睡觉。",
                translation: "Adik lelaki tidur di bilik.",
                wordsBank: ["弟弟", "妹妹", "哥哥", "在", "房间", "睡觉", "玩", "做", "功课"]
            },
            {
                id: 8,
                words: ["我们", "每天", "去", "学校"],
                correct: "我们每天去学校。",
                translation: "Kami pergi ke sekolah setiap hari.",
                wordsBank: ["我们", "他们", "每天", "早上", "去", "来", "学校", "公园", "家"]
            },
            {
                id: 9,
                words: ["猫", "和", "狗", "是", "动物"],
                correct: "猫和狗是动物。",
                translation: "Kucing dan anjing adalah haiwan.",
                wordsBank: ["猫", "狗", "鸟", "鱼", "和", "是", "动物", "朋友", "宠物"]
            },
            {
                id: 10,
                words: ["我", "想", "吃", "水果"],
                correct: "我想吃水果。",
                translation: "Saya ingin makan buah.",
                wordsBank: ["我", "想", "要", "吃", "喝", "水果", "水", "饭", "面"]
            }
        ];
        
        let currentSentence = null;
        let completedSentences = 0;
        const target = 10;
        let currentWords = [];
        
        // 初始化游戏
        function initGame() {
            // 加载进度
            loadProgress();
            
            // 开始新的句子
            newSentence();
            
            // 初始化拖放功能
            initDragAndDrop();
        }
        
        // 开始新的句子
        function newSentence() {
            // 随机选择一个句子
            const availableSentences = sentenceDatabase.filter(s => 
                !localStorage.getItem(`sentence_${s.id}_completed`)
            );
            
            if (availableSentences.length === 0) {
                // 如果所有句子都完成了，重新开始
                resetAllSentences();
                currentSentence = sentenceDatabase[0];
            } else {
                const randomIndex = Math.floor(Math.random() * availableSentences.length);
                currentSentence = availableSentences[randomIndex];
            }
            
            // 显示句子模板
            document.getElementById('currentTemplate').textContent = 
                `用提供的词语建造一个完整的句子。句子应该包含：${currentSentence.words.join('、')}`;
            
            // 清空句子区域
            clearSentence();
            
            // 生成词语银行
            generateWordBank();
            
            // 更新进度显示
            updateScore();
        }
        
        // 生成词语银行
        function generateWordBank() {
            const wordBank = document.getElementById('wordBank');
            wordBank.innerHTML = '';
            
            // 添加正确的词语和一些干扰词语
            const allWords = [...currentSentence.wordsBank];
            
            // 打乱顺序
            const shuffledWords = [...allWords].sort(() => Math.random() - 0.5);
            
            shuffledWords.forEach(word => {
                const wordCard = document.createElement('div');
                wordCard.className = 'word-card';
                wordCard.textContent = word;
                wordCard.draggable = true;
                wordCard.dataset.word = word;
                
                wordCard.addEventListener('dragstart', dragStart);
                
                wordBank.appendChild(wordCard);
            });
        }
        
        // 初始化拖放功能
        function initDragAndDrop() {
            const sentenceArea = document.getElementById('sentenceArea');
            
            sentenceArea.addEventListener('dragover', dragOver);
            sentenceArea.addEventListener('drop', drop);
        }
        
        // 拖放事件处理
        function dragStart(e) {
            e.dataTransfer.setData('text/plain', e.target.dataset.word);
            e.dataTransfer.effectAllowed = 'move';
        }
        
        function dragOver(e) {
            e.preventDefault();
            e.dataTransfer.dropEffect = 'move';
        }
        
        function drop(e) {
            e.preventDefault();
            const word = e.dataTransfer.getData('text/plain');
            addWordToSentence(word);
        }
        
        // 添加词语到句子
        function addWordToSentence(word) {
            const sentenceArea = document.getElementById('sentenceArea');
            
            // 移除空状态提示
            const placeholder = sentenceArea.querySelector('.empty-placeholder');
            if (placeholder) {
                sentenceArea.removeChild(placeholder);
            }
            
            // 创建新的词语元素
            const wordElement = document.createElement('div');
            wordElement.className = 'sentence-word';
            wordElement.textContent = word;
            
            // 点击可以移除
            wordElement.onclick = function() {
                sentenceArea.removeChild(this);
                
                // 如果句子区域空了，显示提示
                if (sentenceArea.children.length === 0) {
                    const newPlaceholder = document.createElement('div');
                    newPlaceholder.className = 'empty-placeholder';
                    newPlaceholder.textContent = '把词语卡片拖到这里建造句子...';
                    sentenceArea.appendChild(newPlaceholder);
                }
            };
            
            sentenceArea.appendChild(wordElement);
            
            // 播放音效
            playDropSound();
        }
        
        // 清空句子
        function clearSentence() {
            const sentenceArea = document.getElementById('sentenceArea');
            sentenceArea.innerHTML = '';
            
            const placeholder = document.createElement('div');
            placeholder.className = 'empty-placeholder';
            placeholder.textContent = '把词语卡片拖到这里建造句子...';
            sentenceArea.appendChild(placeholder);
        }
        
        // 检查句子
        function checkSentence() {
            const sentenceArea = document.getElementById('sentenceArea');
            const words = Array.from(sentenceArea.querySelectorAll('.sentence-word'))
                .map(el => el.textContent);
            
            const userSentence = words.join('');
            const correctSentence = currentSentence.words.join('');
            
            if (userSentence === correctSentence) {
                // 句子正确
                markSentenceComplete();
                playSuccessSound();
                
                alert(`✅ 太棒了！你的句子完全正确！\n\n正确句子：${currentSentence.correct}\n马来文：${currentSentence.translation}`);
                
                // 增加完成计数
                completedSentences++;
                updateScore();
                
                // 检查是否完成所有句子
                if (completedSentences >= target) {
                    completeGame();
                } else {
                    // 继续下一个句子
                    setTimeout(() => {
                        newSentence();
                    }, 1000);
                }
            } else {
                // 句子不正确
                playErrorSound();
                
                alert(`❌ 再试一次！\n\n你的句子：${words.join(' ')}\n正确句子：${currentSentence.correct}\n\n提示：句子应该包含这些词语：${currentSentence.words.join('、')}`);
            }
        }
        
        // 标记句子完成
        function markSentenceComplete() {
            if (currentSentence) {
                localStorage.setItem(`sentence_${currentSentence.id}_completed`, 'true');
            }
        }
        
        // 重置所有句子
        function resetAllSentences() {
            for (let i = 1; i <= sentenceDatabase.length; i++) {
                localStorage.removeItem(`sentence_${i}_completed`);
            }
            completedSentences = 0;
            updateScore();
        }
        
        // 显示例子
        function showExample() {
            const exampleBox = document.getElementById('exampleBox');
            const examplesList = document.getElementById('examplesList');
            
            if (exampleBox.style.display === 'none') {
                examplesList.innerHTML = '';
                
                sentenceDatabase.forEach(sentence => {
                    const isCompleted = localStorage.getItem(`sentence_${sentence.id}_completed`) === 'true';
                    const checkmark = isCompleted ? '✅ ' : '';
                    
                    const exampleDiv = document.createElement('div');
                    exampleDiv.className = 'sentence-example';
                    exampleDiv.innerHTML = `
                        ${checkmark}<strong>${sentence.correct}</strong><br>
                        <small style="color: #666;">${sentence.translation}</small>
                    `;
                    
                    examplesList.appendChild(exampleDiv);
                });
                
                exampleBox.style.display = 'block';
            } else {
                exampleBox.style.display = 'none';
            }
        }
        
        // 更新分数
        function updateScore() {
            document.getElementById('score').textContent = completedSentences;
            document.getElementById('completedCount').textContent = completedSentences;
            
            // 保存进度
            saveProgress();
        }
        
        // 完成游戏
        function completeGame() {
            const successMessage = document.getElementById('successMessage');
            successMessage.style.display = 'block';
            
            // 保存完成状态
            localStorage.setItem('level2_completed', 'true');
        }
        
        // 前往下一关
        function goToNextLevel() {
            window.location.href = 'story.html';
        }
        
        // 播放音效
        function playDropSound() {
            try {
                const audioContext = new (window.AudioContext || window.webkitAudioContext)();
                const oscillator = audioContext.createOscillator();
                const gainNode = audioContext.createGain();
                
                oscillator.connect(gainNode);
                gainNode.connect(audioContext.destination);
                
                oscillator.frequency.value = 440.00; // A4
                oscillator.type = 'sine';
                
                gainNode.gain.setValueAtTime(0.05, audioContext.currentTime);
                gainNode.gain.exponentialRampToValueAtTime(0.01, audioContext.currentTime + 0.1);
                
                oscillator.start(audioContext.currentTime);
                oscillator.stop(audioContext.currentTime + 0.1);
            } catch (e) {
                // 如果音频不支持，静默失败
            }
        }
        
        function playSuccessSound() {
            try {
                const audioContext = new (window.AudioContext || window.webkitAudioContext)();
                const notes = [523.25, 659.25, 783.99]; // C5, E5, G5
                
                notes.forEach((freq, index) => {
                    setTimeout(() => {
                        const oscillator = audioContext.createOscillator();
                        const gainNode = audioContext.createGain();
                        
                        oscillator.connect(gainNode);
                        gainNode.connect(audioContext.destination);
                        
                        oscillator.frequency.value = freq;
                        oscillator.type = 'sine';
                        
                        gainNode.gain.setValueAtTime(0.1, audioContext.currentTime);
                        gainNode.gain.exponentialRampToValueAtTime(0.01, audioContext.currentTime + 0.3);
                        
                        oscillator.start(audioContext.currentTime);
                        oscillator.stop(audioContext.currentTime + 0.3);
                    }, index * 150);
                });
            } catch (e) {
                console.log('音效播放失败');
            }
        }
        
        function playErrorSound() {
            try {
                const audioContext = new (window.AudioContext || window.webkitAudioContext)();
                const oscillator = audioContext.createOscillator();
                const gainNode = audioContext.createGain();
                
                oscillator.connect(gainNode);
                gainNode.connect(audioContext.destination);
                
                oscillator.frequency.value = 392.00; // G4
                oscillator.type = 'sine';
                
                gainNode.gain.setValueAtTime(0.1, audioContext.currentTime);
                gainNode.gain.exponentialRampToValueAtTime(0.01, audioContext.currentTime + 0.5);
                
                oscillator.start(audioContext.currentTime);
                oscillator.stop(audioContext.currentTime + 0.5);
            } catch (e) {
                // 如果音频不支持，静默失败
            }
        }
        
        // 保存进度
        function saveProgress() {
            const progress = {
                completedSentences: completedSentences,
                timestamp: new Date().toISOString()
            };
            localStorage.setItem('sentence_game_progress', JSON.stringify(progress));
        }
        
        // 加载进度
        function loadProgress() {
            // 加载完成计数
            const saved = localStorage.getItem('sentence_game_progress');
            if (saved) {
                try {
                    const progress = JSON.parse(saved);
                    completedSentences = progress.completedSentences || 0;
                } catch (e) {
                    console.log('加载进度失败');
                }
            }
            
            // 更新显示
            updateScore();
            
            // 检查是否已经完成
            if (completedSentences >= target) {
                completeGame();
            }
        }
        
        // 页面加载时初始化游戏
        window.onload = function() {
            initGame();
            
            // 添加键盘快捷键支持
            document.addEventListener('keydown', function(e) {
                if (e.key === 'Escape') {
                    window.location.href = 'index.html';
                }
                if (e.key === 'n' || e.key === 'N') {
                    newSentence();
                }
                if (e.key === 'c' || e.key === 'C') {
                    checkSentence();
                }
                if (e.key === 'e' || e.key === 'E') {
                    showExample();
                }
            });
        };
    </script>
</body>
</html>`,

            // 5. 第三关 - 故事拼图城
            "story.html": `<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>故事拼图城 - 华语写作探险岛</title>
    <link rel="stylesheet" href="styles.css">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        .game-container {
            max-width: 1000px;
            margin: 0 auto;
            padding: 20px;
        }
        
        .game-header {
            background: linear-gradient(135deg, #FFD166 0%, #FFB347 100%);
            color: #333;
            padding: 20px;
            border-radius: 20px;
            margin-bottom: 30px;
            text-align: center;
        }
        
        .back-button {
            position: absolute;
            top: 20px;
            left: 20px;
            background: white;
            color: #333;
            text-decoration: none;
            padding: 10px 20px;
            border-radius: 25px;
            display: flex;
            align-items: center;
            gap: 8px;
            font-weight: 600;
            box-shadow: 0 3px 10px rgba(0,0,0,0.1);
        }
        
        .story-selection {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 20px;
            margin: 30px 0;
        }
        
        .story-card {
            background: white;
            border-radius: 15px;
            padding: 25px;
            cursor: pointer;
            transition: all 0.3s;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
            border: 3px solid transparent;
        }
        
        .story-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 25px rgba(0,0,0,0.15);
            border-color: #FFD166;
        }
        
        .story-card.selected {
            border-color: #4ECDC4;
            background: #f0f9f8;
        }
        
        .story-title {
            color: #2c3e50;
            font-size: 20px;
            margin-bottom: 10px;
            display: flex;
            align-items: center;
            gap: 10px;
        }
        
        .difficulty {
            display: inline-block;
            padding: 5px 12px;
            border-radius: 20px;
            font-size: 14px;
            font-weight: 600;
            margin-bottom: 15px;
        }
        
        .difficulty.easy {
            background: #E8F5E9;
            color: #4CAF50;
        }
        
        .difficulty.medium {
            background: #FFF3E0;
            color: #FF9800;
        }
        
        .story-preview {
            color: #666;
            font-size: 15px;
            line-height: 1.6;
            margin-bottom: 15px;
        }
        
        .puzzle-area {
            display: none;
            margin: 30px 0;
        }
        
        .original-story {
            background: #E3F2FD;
            padding: 20px;
            border-radius: 15px;
            margin-bottom: 25px;
            border-left: 5px solid #2196F3;
        }
        
        .puzzle-pieces {
            background: white;
            padding: 20px;
            border-radius: 15px;
            margin: 20px 0;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
            min-height: 150px;
            display: flex;
            flex-wrap: wrap;
            gap: 15px;
            align-items: center;
            justify-content: center;
        }
        
        .puzzle-piece {
            background: linear-gradient(135deg, #FF9E6D, #FF6B6B);
            color: white;
            padding: 15px 25px;
            border-radius: 10px;
            cursor: grab;
            font-size: 16px;
            font-weight: 600;
            transition: all 0.3s;
            user-select: none;
            text-align: center;
            max-width: 100%;
        }
        
        .puzzle-piece:hover {
            transform: translateY(-3px);
            box-shadow: 0 5px 15px rgba(255, 107, 107, 0.3);
        }
        
        .story-board {
            background: #FFF9C4;
            min-height: 300px;
            border: 3px dashed #FFD166;
            border-radius: 15px;
            margin: 25px 0;
            padding: 20px;
            display: flex;
            flex-direction: column;
            gap: 15px;
        }
        
        .story-slot {
            min-height: 60px;
            border: 2px dashed #95a5a6;
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #95a5a6;
            font-style: italic;
            transition: all 0.3s;
        }
        
        .story-slot.filled {
            border: 2px solid #4ECDC4;
            background: #f0f9f8;
            color: #333;
        }
        
        .controls {
            text-align: center;
            margin: 30px 0;
        }
        
        .control-button {
            background: linear-gradient(135deg, #4ECDC4 0%, #44A08D 100%);
            color: white;
            border: none;
            padding: 15px 30px;
            margin: 10px;
            border-radius: 25px;
            font-size: 16px;
            font-weight: 600;
            cursor: pointer;
            display: inline-flex;
            align-items: center;
            gap: 10px;
            transition: transform 0.3s;
        }
        
        .control-button:hover {
            transform: translateY(-3px);
        }
        
        .progress-board {
            background: white;
            padding: 20px;
            border-radius: 15px;
            margin: 20px 0;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
            text-align: center;
        }
        
        .progress-number {
            font-size: 36px;
            font-weight: bold;
            color: #4ECDC4;
            margin: 10px 0;
        }
        
        .success-message {
            background: linear-gradient(135deg, #4ECDC4, #44A08D);
            color: white;
            padding: 30px;
            border-radius: 20px;
            text-align: center;
            margin: 30px 0;
            display: none;
            animation: fadeIn 0.5s ease;
        }
        
        .story-text {
            background: white;
            padding: 15px;
            border-radius: 10px;
            margin: 10px 0;
            border-left: 4px solid #FFD166;
            line-height: 1.6;
        }
        
        .hint-box {
            background: #F3E5F5;
            padding: 20px;
            border-radius: 15px;
            margin: 20px 0;
            border-left: 5px solid #9C27B0;
            display: none;
        }
        
        .translation {
            color: #666;
            font-size: 14px;
            margin-top: 10px;
            font-style: italic;
            border-top: 1px solid #eee;
            padding-top: 10px;
        }
    </style>
</head>
<body>
    <a href="index.html" class="back-button">
        <i class="fas fa-arrow-left"></i> 返回主页
    </a>
    
    <div class="game-container">
        <div class="game-header">
            <h1><i class="fas fa-shapes"></i> 第三关：故事拼图城</h1>
            <p>将句子拼成完整的故事，学习故事结构！</p>
        </div>
        
        <div class="progress-board">
            <h3>故事完成进度</h3>
            <div class="progress-number" id="progressCount">0</div>
            <p>已完成：<span id="completedStories">0</span>/3 个故事</p>
        </div>
        
        <!-- 故事选择区 -->
        <div id="storySelection">
            <div class="instruction-box" style="background: #E3F2FD; padding: 20px; border-radius: 15px; margin-bottom: 20px;">
                <h3><i class="fas fa-info-circle"></i> 游戏说明：</h3>
                <p>1. 选择一个你想要完成的故事</p>
                <p>2. 阅读完整的故事</p>
                <p>3. 将打乱的句子按正确顺序排列</p>
                <p>4. 拖动句子到故事板的正确位置</p>
                <p>5. 点击"检查答案"看看你的排列是否正确</p>
                <p>6. 目标是完成3个不同的故事！</p>
            </div>
            
            <div class="story-selection">
                <!-- 故事卡片会动态生成 -->
            </div>
            
            <div class="controls">
                <button class="control-button" onclick="startSelectedStory()" id="startButton" disabled>
                    <i class="fas fa-play-circle"></i> 开始拼图
                </button>
                <button class="control-button" onclick="showAllStories()">
                    <i class="fas fa-book"></i> 查看所有故事
                </button>
            </div>
        </div>
        
        <!-- 拼图游戏区 -->
        <div class="puzzle-area" id="puzzleArea">
            <div class="original-story">
                <h3><i class="fas fa-book-reader"></i> 完整故事：</h3>
                <div id="fullStory"></div>
                <button class="control-button" onclick="showHint()" style="margin-top: 15px; background: #FFD166; color: #333;">
                    <i class="fas fa-lightbulb"></i> 显示提示
                </button>
            </div>
            
            <div class="hint-box" id="hintBox">
                <h3><i class="fas fa-lightbulb"></i> 提示：</h3>
                <p id="hintContent"></p>
            </div>
            
            <div class="puzzle-pieces" id="puzzlePieces">
                <!-- 打乱的句子会在这里显示 -->
            </div>
            
            <h3><i class="fas fa-layer-group"></i> 故事板：</h3>
            <div class="story-board" id="storyBoard">
                <!-- 故事槽位会在这里动态生成 -->
            </div>
            
            <div class="controls">
                <button class="control-button" onclick="checkPuzzle()">
                    <i class="fas fa-check-circle"></i> 检查答案
                </button>
                <button class="control-button" onclick="resetPuzzle()">
                    <i class="fas fa-redo"></i> 重新开始
                </button>
                <button class="control-button" onclick="showSolution()">
                    <i class="fas fa-eye"></i> 显示答案
                </button>
                <button class="control-button" onclick="backToSelection()">
                    <i class="fas fa-arrow-left"></i> 选择其他故事
                </button>
            </div>
        </div>
        
        <div class="success-message" id="successMessage">
            <h2><i class="fas fa-trophy"></i> 恭喜你！</h2>
            <p>你已经成功完成了3个故事！</p>
            <p style="font-size: 24px; margin: 20px 0;">📖 ✨ 🎓</p>
            <p>现在你可以前往最后一关了！</p>
            <button class="control-button" onclick="goToNextLevel()" style="margin-top: 20px;">
                <i class="fas fa-arrow-right"></i> 前往第四关：我的故事屋
            </button>
        </div>
    </div>
    
    <script>
        // 故事数据库
        const storyDatabase = [
            {
                id: 1,
                title: "我的家庭",
                difficulty: "easy",
                sentences: [
                    "我有一个快乐的家庭。",
                    "家里有爸爸、妈妈和我。",
                    "爸爸是老师，妈妈是医生。",
                    "我们每天晚上一起吃饭。",
                    "周末我们去公园玩。",
                    "我爱我的家庭。"
                ],
                translation: [
                    "Saya mempunyai keluarga yang bahagia.",
                    "Di rumah ada ayah, ibu dan saya.",
                    "Ayah adalah guru, ibu adalah doktor.",
                    "Kami makan bersama setiap malam.",
                    "Pada hujung minggu kami pergi ke taman bermain.",
                    "Saya sayang keluarga saya."
                ],
                hint: "故事通常以介绍开始，然后是细节，最后是感受。"
            },
            {
                id: 2,
                title: "在学校的一天",
                difficulty: "easy",
                sentences: [
                    "早上七点，我起床去学校。",
                    "在学校，我见到老师和同学。",
                    "我们学习华语、数学和科学。",
                    "休息时间，我和朋友一起玩。",
                    "下午我回家做功课。",
                    "今天在学校很开心。"
                ],
                translation: [
                    "Pada pukul tujuh pagi, saya bangun dan pergi ke sekolah.",
                    "Di sekolah, saya berjumpa cikgu dan rakan sekelas.",
                    "Kami belajar Bahasa Cina, Matematik dan Sains.",
                    "Pada waktu rehat, saya bermain dengan kawan.",
                    "Pada waktu petang, saya pulang ke rumah dan membuat kerja rumah.",
                    "Hari ini sangat gembira di sekolah."
                ],
                hint: "按照时间顺序排列：早上 → 在学校 → 休息 → 下午 → 感受"
            },
            {
                id: 3,
                title: "周末活动",
                difficulty: "medium",
                sentences: [
                    "星期六早上，天气很好。",
                    "我们全家去动物园。",
                    "我看到很多动物：老虎、大象和猴子。",
                    "猴子很可爱，会爬树。",
                    "我们在动物园野餐。",
                    "这是一个快乐的周末。"
                ],
                translation: [
                    "Pada pagi Sabtu, cuaca sangat baik.",
                    "Seluruh keluarga kami pergi ke zoo.",
                    "Saya melihat banyak haiwan: harimau, gajah dan monyet.",
                    "Monyet sangat comel, mereka pandai memanjat pokok.",
                    "Kami berkelah di zoo.",
                    "Ini adalah hujung minggu yang gembira."
                ],
                hint: "从时间开始，然后去哪里，看到什么，做什么，最后总结"
            },
            {
                id: 4,
                title: "开斋节",
                difficulty: "medium",
                sentences: [
                    "今天是开斋节。",
                    "早上，我们穿新衣服去清真寺。",
                    "回家后，家人一起吃饭。",
                    "我们吃椰浆饭和仁当鸡。",
                    "亲戚朋友来我们家拜访。",
                    "大家说'开斋节快乐'。"
                ],
                translation: [
                    "Hari ini adalah Hari Raya Aidilfitri.",
                    "Pada waktu pagi, kami memakai baju baru dan pergi ke masjid.",
                    "Selepas pulang ke rumah, keluarga makan bersama.",
                    "Kami makan nasi lemak dan ayam rendang.",
                    "Saudara-mara dan kawan datang melawat rumah kami.",
                    "Semua orang berkata 'Selamat Hari Raya'."
                ],
                hint: "节日庆祝通常从节日当天开始，然后是活动、食物、社交，最后是祝福"
            },
            {
                id: 5,
                title: "马来西亚美食",
                difficulty: "medium",
                sentences: [
                    "马来西亚有很多好吃的食物。",
                    "我喜欢吃椰浆饭和沙爹。",
                    "妈妈会做美味的咖喱面。",
                    "天气热的时候，我喝冰奶茶。",
                    "水果有榴莲、芒果和山竹。",
                    "马来西亚食物真好吃！"
                ],
                translation: [
                    "Malaysia mempunyai banyak makanan yang sedap.",
                    "Saya suka makan nasi lemak dan satay.",
                    "Ibu pandai memasak mi kari yang sedap.",
                    "Apabila cuaca panas, saya minum teh tarik ais.",
                    "Buah-buahan ada durian, mangga dan manggis.",
                    "Makanan Malaysia memang sedap!"
                ],
                hint: "从总体介绍开始，然后具体例子，最后总结感受"
            }
        ];
        
        let selectedStory = null;
        let completedStories = 0;
        const target = 3;
        let shuffledSentences = [];
        let storySlots = [];
        
        // 初始化游戏
        function initGame() {
            // 加载进度
            loadProgress();
            
            // 生成故事选择卡片
            generateStoryCards();
            
            // 初始化拖放功能
            initDragAndDrop();
        }
        
        // 生成故事选择卡片
        function generateStoryCards() {
            const storySelection = document.querySelector('.story-selection');
            storySelection.innerHTML = '';
            
            storyDatabase.forEach(story => {
                const isCompleted = localStorage.getItem(`story_${story.id}_completed`) === 'true';
                const checkmark = isCompleted ? '✅ ' : '';
                
                const storyCard = document.createElement('div');
                storyCard.className = 'story-card';
                storyCard.dataset.id = story.id;
                
                if (isCompleted) {
                    storyCard.classList.add('completed');
                }
                
                storyCard.innerHTML = `
                    <div class="story-title">
                        <i class="fas fa-book"></i>
                        ${checkmark}${story.title}
                    </div>
                    <div class="difficulty ${story.difficulty}">
                        ${story.difficulty === 'easy' ? '简单' : '中等'}
                    </div>
                    <div class="story-preview">
                        ${story.sentences[0]}...
                    </div>
                    <div style="color: #666; font-size: 14px;">
                        有 ${story.sentences.length} 个句子需要排列
                        ${isCompleted ? '<br><span style="color: #4CAF50;">✓ 已完成</span>' : ''}
                    </div>
                `;
                
                storyCard.onclick = () => selectStory(story);
                
                storySelection.appendChild(storyCard);
            });
        }
        
        // 选择故事
        function selectStory(story) {
            // 移除之前的选择
            document.querySelectorAll('.story-card').forEach(card => {
                card.classList.remove('selected');
            });
            
            // 标记选中的卡片
            const selectedCard = document.querySelector(`.story-card[data-id="${story.id}"]`);
            selectedCard.classList.add('selected');
            
            // 保存选中的故事
            selectedStory = story;
            
            // 启用开始按钮
            document.getElementById('startButton').disabled = false;
        }
        
        // 开始选中的故事
        function startSelectedStory() {
            if (!selectedStory) {
                alert('请先选择一个故事！');
                return;
            }
            
            // 切换到拼图界面
            document.getElementById('storySelection').style.display = 'none';
            document.getElementById('puzzleArea').style.display = 'block';
            
            // 显示完整故事
            displayFullStory();
            
            // 生成拼图
            generatePuzzle();
        }
        
        // 显示完整故事
        function displayFullStory() {
            const fullStory = document.getElementById('fullStory');
            fullStory.innerHTML = '';
            
            selectedStory.sentences.forEach((sentence, index) => {
                const storyText = document.createElement('div');
                storyText.className = 'story-text';
                storyText.innerHTML = `
                    <strong>${index + 1}.</strong> ${sentence}
                    <div class="translation">${selectedStory.translation[index]}</div>
                `;
                fullStory.appendChild(storyText);
            });
        }
        
        // 生成拼图
        function generatePuzzle() {
            // 复制并打乱句子
            shuffledSentences = [...selectedStory.sentences].sort(() => Math.random() - 0.5);
            
            // 显示拼图片
            const puzzlePieces = document.getElementById('puzzlePieces');
            puzzlePieces.innerHTML = '';
            
            shuffledSentences.forEach((sentence, index) => {
                const piece = document.createElement('div');
                piece.className = 'puzzle-piece';
                piece.textContent = sentence;
                piece.draggable = true;
                piece.dataset.index = index;
                piece.dataset.originalIndex = selectedStory.sentences.indexOf(sentence);
                
                piece.addEventListener('dragstart', dragStart);
                
                puzzlePieces.appendChild(piece);
            });
            
            // 生成故事板槽位
            const storyBoard = document.getElementById('storyBoard');
            storyBoard.innerHTML = '';
            storySlots = [];
            
            selectedStory.sentences.forEach((_, index) => {
                const slot = document.createElement('div');
                slot.className = 'story-slot';
                slot.dataset.position = index;
                slot.textContent = `第 ${index + 1} 句`;
                
                slot.addEventListener('dragover', dragOver);
                slot.addEventListener('drop', drop);
                
                storyBoard.appendChild(slot);
                storySlots.push(null);
            });
            
            // 隐藏提示框
            document.getElementById('hintBox').style.display = 'none';
        }
        
        // 初始化拖放功能
        function initDragAndDrop() {
            // 已经在generatePuzzle中初始化了
        }
        
        // 拖放事件处理
        function dragStart(e) {
            e.dataTransfer.setData('text/plain', e.target.dataset.originalIndex);
            e.dataTransfer.setData('text/html', e.target.textContent);
            e.dataTransfer.effectAllowed = 'move';
        }
        
        function dragOver(e) {
            e.preventDefault();
            e.dataTransfer.dropEffect = 'move';
        }
        
        function drop(e) {
            e.preventDefault();
            const originalIndex = parseInt(e.dataTransfer.getData('text/plain'));
            const sentence = e.dataTransfer.getData('text/html');
            const position = parseInt(e.target.dataset.position);
            
            // 检查这个槽位是否已经被占用
            if (storySlots[position] !== null) {
                alert('这个位置已经有句子了！');
                return;
            }
            
            // 放置句子到槽位
            placeSentenceInSlot(sentence, originalIndex, position);
            
            // 播放音效
            playDropSound();
        }
        
        // 放置句子到槽位
        function placeSentenceInSlot(sentence, originalIndex, position) {
            const slot = document.querySelector(`.story-slot[data-position="${position}"]`);
            
            // 更新槽位内容
            slot.innerHTML = `
                <div style="padding: 10px; text-align: left; width: 100%;">
                    <strong>${position + 1}.</strong> ${sentence}
                    <button onclick="removeFromSlot(${position})" style="float: right; background: #FF6B6B; color: white; border: none; padding: 5px 10px; border-radius: 5px; cursor: pointer; font-size: 12px;">
                        移除
                    </button>
                </div>
            `;
            slot.classList.add('filled');
            
            // 保存到数组
            storySlots[position] = {
                sentence: sentence,
                originalIndex: originalIndex
            };
            
            // 检查是否所有槽位都填满了
            checkIfAllFilled();
        }
        
        // 从槽位移除句子
        function removeFromSlot(position) {
            const slot = document.querySelector(`.story-slot[data-position="${position}"]`);
            
            // 重置槽位
            slot.innerHTML = `第 ${parseInt(position) + 1} 句`;
            slot.classList.remove('filled');
            
            // 从数组中移除
            storySlots[position] = null;
            
            // 播放音效
            playRemoveSound();
        }
        
        // 检查是否所有槽位都填满了
        function checkIfAllFilled() {
            const allFilled = storySlots.every(slot => slot !== null);
            return allFilled;
        }
        
        // 检查拼图
        function checkPuzzle() {
            if (!checkIfAllFilled()) {
                alert('请先填满所有句子位置！');
                return;
            }
            
            // 检查顺序是否正确
            let isCorrect = true;
            for (let i = 0; i < storySlots.length; i++) {
                if (storySlots[i] && storySlots[i].originalIndex !== i) {
                    isCorrect = false;
                    break;
                }
            }
            
            if (isCorrect) {
                // 拼图正确
                markStoryComplete();
                playSuccessSound();
                
                alert(`✅ 太棒了！你正确地排列了故事！\n\n故事标题：${selectedStory.title}\n\n现在你可以选择下一个故事！`);
                
                // 增加完成计数
                completedStories++;
                updateProgress();
                
                // 检查是否完成所有故事
                if (completedStories >= target) {
                    completeGame();
                } else {
                    // 回到选择界面
                    setTimeout(() => {
                        backToSelection();
                    }, 1500);
                }
            } else {
                // 拼图不正确
                playErrorSound();
                
                alert(`❌ 再试一次！\n\n有些句子的位置不正确。\n提示：${selectedStory.hint}`);
            }
        }
        
        // 显示提示
        function showHint() {
            const hintBox = document.getElementById('hintBox');
            const hintContent = document.getElementById('hintContent');
            
            hintContent.textContent = selectedStory.hint;
            hintBox.style.display = 'block';
        }
        
        // 显示答案
        function showSolution() {
            if (confirm('确定要显示答案吗？这样你就不能获得这个故事的完成奖励了。')) {
                // 清空所有槽位
                storySlots.forEach((_, index) => {
                    removeFromSlot(index);
                });
                
                // 按正确顺序填充
                selectedStory.sentences.forEach((sentence, index) => {
                    placeSentenceInSlot(sentence, index, index);
                });
                
                alert('答案已显示！现在你可以看到正确的顺序了。');
            }
        }
        
        // 重置拼图
        function resetPuzzle() {
            if (confirm('确定要重新开始这个拼图吗？')) {
                generatePuzzle();
            }
        }
        
        // 回到选择界面
        function backToSelection() {
            document.getElementById('storySelection').style.display = 'block';
            document.getElementById('puzzleArea').style.display = 'none';
            
            // 重新生成故事卡片（更新完成状态）
            generateStoryCards();
            
            // 重置选择
            selectedStory = null;
            document.getElementById('startButton').disabled = true;
        }
        
        // 显示所有故事
        function showAllStories() {
            let storiesText = '<h3>所有故事：</h3>';
            
            storyDatabase.forEach(story => {
                const isCompleted = localStorage.getItem(`story_${story.id}_completed`) === 'true';
                const status = isCompleted ? '✅ 已完成' : '🔄 未完成';
                
                storiesText += `
                    <div class="story-text" style="margin: 15px 0;">
                        <strong>${story.title}</strong> (${story.difficulty === 'easy' ? '简单' : '中等'}) - ${status}
                        <div style="font-size: 14px; color: #666; margin-top: 5px;">
                            句子数量：${story.sentences.length}
                        </div>
                    </div>
                `;
            });
            
            alertWithHTML(storiesText);
        }
        
        // 标记故事完成
        function markStoryComplete() {
            if (selectedStory) {
                localStorage.setItem(`story_${selectedStory.id}_completed`, 'true');
            }
        }
        
        // 更新进度
        function updateProgress() {
            document.getElementById('progressCount').textContent = completedStories;
            document.getElementById('completedStories').textContent = completedStories;
            
            // 保存进度
            saveProgress();
        }
        
        // 完成游戏
        function completeGame() {
            const successMessage = document.getElementById('successMessage');
            successMessage.style.display = 'block';
            
            // 保存完成状态
            localStorage.setItem('level3_completed', 'true');
        }
        
        // 前往下一关
        function goToNextLevel() {
            window.location.href = 'write.html';
        }
        
        // 播放音效
        function playDropSound() {
            try {
                const audioContext = new (window.AudioContext || window.webkitAudioContext)();
                const oscillator = audioContext.createOscillator();
                const gainNode = audioContext.createGain();
                
                oscillator.connect(gainNode);
                gainNode.connect(audioContext.destination);
                
                oscillator.frequency.value = 440.00;
                oscillator.type = 'sine';
                
                gainNode.gain.setValueAtTime(0.05, audioContext.currentTime);
                gainNode.gain.exponentialRampToValueAtTime(0.01, audioContext.currentTime + 0.1);
                
                oscillator.start(audioContext.currentTime);
                oscillator.stop(audioContext.currentTime + 0.1);
            } catch (e) {
                // 如果音频不支持，静默失败
            }
        }
        
        function playRemoveSound() {
            try {
                const audioContext = new (window.AudioContext || window.webkitAudioContext)();
                const oscillator = audioContext.createOscillator();
                const gainNode = audioContext.createGain();
                
                oscillator.connect(gainNode);
                gainNode.connect(audioContext.destination);
                
                oscillator.frequency.value = 392.00;
                oscillator.type = 'sine';
                
                gainNode.gain.setValueAtTime(0.05, audioContext.currentTime);
                gainNode.gain.exponentialRampToValueAtTime(0.01, audioContext.currentTime + 0.1);
                
                oscillator.start(audioContext.currentTime);
                oscillator.stop(audioContext.currentTime + 0.1);
            } catch (e) {
                // 如果音频不支持，静默失败
            }
        }
        
        function playSuccessSound() {
            try {
                const audioContext = new (window.AudioContext || window.webkitAudioContext)();
                const notes = [523.25, 659.25, 783.99];
                
                notes.forEach((freq, index) => {
                    setTimeout(() => {
                        const oscillator = audioContext.createOscillator();
                        const gainNode = audioContext.createGain();
                        
                        oscillator.connect(gainNode);
                        gainNode.connect(audioContext.destination);
                        
                        oscillator.frequency.value = freq;
                        oscillator.type = 'sine';
                        
                        gainNode.gain.setValueAtTime(0.1, audioContext.currentTime);
                        gainNode.gain.exponentialRampToValueAtTime(0.01, audioContext.currentTime + 0.3);
                        
                        oscillator.start(audioContext.currentTime);
                        oscillator.stop(audioContext.currentTime + 0.3);
                    }, index * 150);
                });
            } catch (e) {
                console.log('音效播放失败');
            }
        }
        
        function playErrorSound() {
            try {
                const audioContext = new (window.AudioContext || window.webkitAudioContext)();
                const oscillator = audioContext.createOscillator();
                const gainNode = audioContext.createGain();
                
                oscillator.connect(gainNode);
                gainNode.connect(audioContext.destination);
                
                oscillator.frequency.value = 392.00;
                oscillator.type = 'sine';
                
                gainNode.gain.setValueAtTime(0.1, audioContext.currentTime);
                gainNode.gain.exponentialRampToValueAtTime(0.01, audioContext.currentTime + 0.5);
                
                oscillator.start(audioContext.currentTime);
                oscillator.stop(audioContext.currentTime + 0.5);
            } catch (e) {
                // 如果音频不支持，静默失败
            }
        }
        
        // 保存进度
        function saveProgress() {
            const progress = {
                completedStories: completedStories,
                timestamp: new Date().toISOString()
            };
            localStorage.setItem('story_game_progress', JSON.stringify(progress));
        }
        
        // 加载进度
        function loadProgress() {
            // 加载完成计数
            const saved = localStorage.getItem('story_game_progress');
            if (saved) {
                try {
                    const progress = JSON.parse(saved);
                    completedStories = progress.completedStories || 0;
                } catch (e) {
                    console.log('加载进度失败');
                }
            }
            
            // 更新显示
            updateProgress();
            
            // 检查是否已经完成
            if (completedStories >= target) {
                completeGame();
            }
        }
        
        // 辅助函数：显示带HTML的alert
        function alertWithHTML(html) {
            const alertDiv = document.createElement('div');
            alertDiv.style.cssText = `
                position: fixed;
                top: 50%;
                left: 50%;
                transform: translate(-50%, -50%);
                background: white;
                padding: 30px;
                border-radius: 15px;
                box-shadow: 0 10px 30px rgba(0,0,0,0.3);
                z-index: 9999;
                max-width: 80%;
                max-height: 80%;
                overflow-y: auto;
            `;
            
            alertDiv.innerHTML = html + `
                <div style="text-align: center; margin-top: 20px;">
                    <button onclick="this.parentElement.parentElement.remove()" style="padding: 10px 20px; background: #4ECDC4; color: white; border: none; border-radius: 10px; cursor: pointer;">
                        关闭
                    </button>
                </div>
            `;
            
            document.body.appendChild(alertDiv);
            
            // 添加背景遮罩
            const overlay = document.createElement('div');
            overlay.style.cssText = `
                position: fixed;
                top: 0;
                left: 0;
                right: 0;
                bottom: 0;
                background: rgba(0,0,0,0.5);
                z-index: 9998;
            `;
            overlay.onclick = () => {
                document.body.removeChild(overlay);
                document.body.removeChild(alertDiv);
            };
            document.body.appendChild(overlay);
        }
        
        // 页面加载时初始化游戏
        window.onload = function() {
            initGame();
            
            // 添加键盘快捷键支持
            document.addEventListener('keydown', function(e) {
                if (e.key === 'Escape') {
                    if (document.getElementById('puzzleArea').style.display === 'block') {
                        backToSelection();
                    } else {
                        window.location.href = 'index.html';
                    }
                }
            });
        };
    </script>
</body>
</html>`,

            // 6. 第四关 - 我的故事屋
            "write.html": `<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>我的故事屋 - 华语写作探险岛</title>
    <link rel="stylesheet" href="styles.css">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        .game-container {
            max-width: 1000px;
            margin: 0 auto;
            padding: 20px;
        }
        
        .game-header {
            background: linear-gradient(135deg, #9D4EDD 0%, #7B2CBF 100%);
            color: white;
            padding: 20px;
            border-radius: 20px;
            margin-bottom: 30px;
            text-align: center;
        }
        
        .back-button {
            position: absolute;
            top: 20px;
            left: 20px;
            background: white;
            color: #333;
            text-decoration: none;
            padding: 10px 20px;
            border-radius: 25px;
            display: flex;
            align-items: center;
            gap: 8px;
            font-weight: 600;
            box-shadow: 0 3px 10px rgba(0,0,0,0.1);
        }
        
        .writing-workspace {
            background: white;
            border-radius: 20px;
            padding: 30px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            margin-bottom: 30px;
        }
        
        .story-title-input {
            width: 100%;
            padding: 15px;
            font-size: 24px;
            font-weight: bold;
            border: none;
            border-bottom: 3px solid #9D4EDD;
            margin-bottom: 20px;
            outline: none;
            text-align: center;
        }
        
        .story-title-input::placeholder {
            color: #bdc3c7;
            font-weight: normal;
        }
        
        .story-editor {
            min-height: 400px;
            width: 100%;
            padding: 20px;
            font-size: 18px;
            line-height: 1.6;
            border: 2px solid #e0e0e0;
            border-radius: 15px;
            resize: vertical;
            font-family: 'Microsoft YaHei', 'Segoe UI', sans-serif;
            margin-bottom: 20px;
            outline: none;
            transition: border 0.3s;
        }
        
        .story-editor:focus {
            border-color: #9D4EDD;
        }
        
        .word-assistant {
            background: #F3E5F5;
            padding: 20px;
            border-radius: 15px;
            margin: 20px 0;
            border-left: 5px solid #9C27B0;
        }
        
        .assistant-words {
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
            margin: 15px 0;
        }
        
        .word-suggestion {
            background: #9D4EDD;
            color: white;
            padding: 8px 15px;
            border-radius: 20px;
            cursor: pointer;
            font-size: 14px;
            font-weight: 600;
            transition: transform 0.3s;
        }
        
        .word-suggestion:hover {
            transform: translateY(-2px);
        }
        
        .template-box {
            background: #E8F5E9;
            padding: 20px;
            border-radius: 15px;
            margin: 20px 0;
            border-left: 5px solid #4CAF50;
        }
        
        .template-button {
            background: #4CAF50;
            color: white;
            border: none;
            padding: 10px 20px;
            margin: 5px;
            border-radius: 10px;
            cursor: pointer;
            font-size: 14px;
        }
        
        .writing-tools {
            display: flex;
            flex-wrap: wrap;
            gap: 15px;
            margin: 20px 0;
        }
        
        .tool-button {
            background: linear-gradient(135deg, #4ECDC4 0%, #44A08D 100%);
            color: white;
            border: none;
            padding: 12px 20px;
            border-radius: 10px;
            cursor: pointer;
            display: flex;
            align-items: center;
            gap: 10px;
            font-weight: 600;
            transition: transform 0.3s;
        }
        
        .tool-button:hover {
            transform: translateY(-2px);
        }
        
        .story-preview {
            background: #FFF9C4;
            padding: 30px;
            border-radius: 15px;
            margin: 30px 0;
            display: none;
        }
        
        .preview-title {
            color: #2c3e50;
            font-size: 28px;
            text-align: center;
            margin-bottom: 20px;
            padding-bottom: 10px;
            border-bottom: 2px solid #FFD166;
        }
        
        .preview-content {
            font-size: 18px;
            line-height: 1.8;
            color: #333;
            white-space: pre-wrap;
            text-align: left;
        }
        
        .save-success {
            background: #4CAF50;
            color: white;
            padding: 15px;
            border-radius: 10px;
            text-align: center;
            margin: 20px 0;
            display: none;
            animation: fadeIn 0.5s ease;
        }
        
        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }
        
        .story-gallery {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 20px;
            margin: 30px 0;
        }
        
        .saved-story {
            background: white;
            border-radius: 15px;
            padding: 20px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
            border: 2px solid #e0e0e0;
            transition: transform 0.3s;
        }
        
        .saved-story:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 25px rgba(0,0,0,0.15);
            border-color: #9D4EDD;
        }
        
        .story-date {
            color: #95a5a6;
            font-size: 14px;
            margin-bottom: 10px;
        }
        
        .story-excerpt {
            color: #666;
            line-height: 1.6;
            margin: 15px 0;
            max-height: 100px;
            overflow: hidden;
            position: relative;
        }
        
        .story-excerpt:after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 0;
            right: 0;
            height: 40px;
            background: linear-gradient(transparent, white);
        }
        
        .story-actions {
            display: flex;
            gap: 10px;
            margin-top: 15px;
        }
        
        .action-button {
            flex: 1;
            padding: 8px 15px;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            font-size: 14px;
            font-weight: 600;
            text-align: center;
        }
        
        .view-button {
            background: #4ECDC4;
            color: white;
        }
        
        .delete-button {
            background: #FF6B6B;
            color: white;
        }
        
        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: rgba(0,0,0,0.5);
            z-index: 9999;
            align-items: center;
            justify-content: center;
        }
        
        .modal-content {
            background: white;
            padding: 40px;
            border-radius: 20px;
            max-width: 600px;
            width: 90%;
            max-height: 80vh;
            overflow-y: auto;
        }
        
        .modal-title {
            color: #2c3e50;
            font-size: 24px;
            margin-bottom: 20px;
            text-align: center;
        }
        
        .modal-story {
            font-size: 18px;
            line-height: 1.8;
            white-space: pre-wrap;
            margin-bottom: 30px;
        }
        
        .close-modal {
            background: #FF6B6B;
            color: white;
            border: none;
            padding: 12px 30px;
            border-radius: 10px;
            cursor: pointer;
            font-weight: 600;
            display: block;
            margin: 0 auto;
        }
        
        .empty-gallery {
            text-align: center;
            padding: 40px;
            color: #95a5a6;
            font-size: 18px;
            background: white;
            border-radius: 15px;
            border: 2px dashed #bdc3c7;
        }
        
        .character-count {
            text-align: right;
            color: #95a5a6;
            font-size: 14px;
            margin-top: 10px;
        }
        
        .word-count-display {
            background: #4ECDC4;
            color: white;
            padding: 5px 15px;
            border-radius: 20px;
            font-weight: bold;
            display: inline-block;
        }
    </style>
</head>
<body>
    <a href="index.html" class="back-button">
        <i class="fas fa-arrow-left"></i> 返回主页
    </a>
    
    <div class="game-container">
        <div class="game-header">
            <h1><i class="fas fa-pen-fancy"></i> 第四关：我的故事屋</h1>
            <p>创作你自己的华语故事！可以保存、打印和分享</p>
        </div>
        
        <!-- 写作工作区 -->
        <div class="writing-workspace" id="writingWorkspace">
            <h2><i class="fas fa-edit"></i> 创作新故事</h2>
            
            <input type="text" id="storyTitle" class="story-title-input" placeholder="输入故事标题..." maxlength="50">
            
            <div class="word-count-display" id="wordCount">0 字</div>
            
            <textarea id="storyEditor" class="story-editor" placeholder="开始写你的故事吧..."></textarea>
            
            <div class="word-assistant">
                <h3><i class="fas fa-magic"></i> 词语助手</h3>
                <p>点击下面的词语可以添加到你的故事中：</p>
                <div class="assistant-words" id="wordSuggestions">
                    <!-- 词语建议会动态生成 -->
                </div>
                <button class="tool-button" onclick="refreshWordSuggestions()">
                    <i class="fas fa-sync-alt"></i> 刷新词语建议
                </button>
            </div>
            
            <div class="template-box">
                <h3><i class="fas fa-clipboard-list"></i> 故事模板</h3>
                <p>选择一个模板来帮助你开始：</p>
                <div>
                    <button class="template-button" onclick="useTemplate('family')">我的家庭</button>
                    <button class="template-button" onclick="useTemplate('school')">在学校的一天</button>
                    <button class="template-button" onclick="useTemplate('weekend')">周末活动</button>
                    <button class="template-button" onclick="useTemplate('festival')">节日庆祝</button>
                    <button class="template-button" onclick="useTemplate('animal')">我的宠物</button>
                </div>
            </div>
            
            <div class="writing-tools">
                <button class="tool-button" onclick="saveStory()">
                    <i class="fas fa-save"></i> 保存故事
                </button>
                <button class="tool-button" onclick="previewStory()">
                    <i class="fas fa-eye"></i> 预览故事
                </button>
                <button class="tool-button" onclick="clearStory()">
                    <i class="fas fa-trash-alt"></i> 清空故事
                </button>
                <button class="tool-button" onclick="printStory()">
                    <i class="fas fa-print"></i> 打印故事
                </button>
                <button class="tool-button" onclick="toggleGallery()">
                    <i class="fas fa-images"></i> 查看已保存的故事
                </button>
            </div>
            
            <div class="save-success" id="saveSuccess">
                <i class="fas fa-check-circle"></i> 故事已成功保存！
            </div>
        </div>
        
        <!-- 故事预览区 -->
        <div class="story-preview" id="storyPreview">
            <div class="preview-title" id="previewTitle"></div>
            <div class="preview-content" id="previewContent"></div>
            <div style="text-align: center; margin-top: 20px;">
                <button class="tool-button" onclick="hidePreview()" style="background: #FFD166; color: #333;">
                    <i class="fas fa-arrow-left"></i> 返回编辑
                </button>
            </div>
        </div>
        
        <!-- 故事画廊 -->
        <div class="writing-workspace" id="storyGallery" style="display: none;">
            <h2><i class="fas fa-images"></i> 已保存的故事</h2>
            <p>这里保存了你创作的所有故事：</p>
            
            <div class="story-gallery" id="galleryContent">
                <!-- 保存的故事会动态显示在这里 -->
            </div>
            
            <div style="text-align: center; margin-top: 30px;">
                <button class="tool-button" onclick="toggleGallery()">
                    <i class="fas fa-arrow-left"></i> 返回写作
                </button>
                <button class="tool-button" onclick="deleteAllStories()" style="background: #FF6B6B;">
                    <i class="fas fa-trash-alt"></i> 删除所有故事
                </button>
            </div>
        </div>
    </div>
    
    <!-- 故事查看模态框 -->
    <div class="modal" id="storyModal">
        <div class="modal-content">
            <h2 class="modal-title" id="modalTitle"></h2>
            <div class="story-date" id="modalDate"></div>
            <div class="modal-story" id="modalStory"></div>
            <button class="close-modal" onclick="closeModal()">
                <i class="fas fa-times"></i> 关闭
            </button>
        </div>
    </div>
    
    <script>
        // 词语建议库
        const wordSuggestions = [
            // 情绪词语
            "开心", "快乐", "伤心", "生气", "害怕", "兴奋", "惊讶", "紧张",
            
            // 家庭成员
            "爸爸", "妈妈", "哥哥", "姐姐", "弟弟", "妹妹", "爷爷", "奶奶",
            
            // 学校相关
            "学校", "老师", "同学", "朋友", "书本", "铅笔", "教室", "操场",
            
            // 动作
            "跑步", "跳跃", "唱歌", "跳舞", "读书", "写字", "画画", "玩耍",
            
            // 食物
            "米饭", "面条", "水果", "蔬菜", "水", "牛奶", "面包", "蛋糕",
            
            // 颜色
            "红色", "蓝色", "黄色", "绿色", "白色", "黑色", "紫色", "橙色",
            
            // 动物
            "猫", "狗", "鸟", "鱼", "兔子", "老虎", "大象", "猴子",
            
            // 时间
            "今天", "明天", "昨天", "早上", "晚上", "周末", "节日", "假期",
            
            // 连接词
            "然后", "接着", "之后", "最后", "因为", "所以", "但是", "而且",
            
            // 马来西亚特色
            "马来西亚", "谢谢", "对不起", "请", "你好", "再见", "开斋节", "新年"
        ];
        
        // 故事模板
        const storyTemplates = {
            family: {
                title: "我的家庭",
                content: `我有一个快乐的家庭。\n\n家里有爸爸、妈妈和我。爸爸是老师，妈妈是医生。\n\n我们每天晚上一起吃饭。周末我们去公园玩。\n\n我爱我的家庭。`
            },
            school: {
                title: "在学校的一天",
                content: `早上七点，我起床去学校。\n\n在学校，我见到老师和同学。我们学习华语、数学和科学。\n\n休息时间，我和朋友一起玩。下午我回家做功课。\n\n今天在学校很开心。`
            },
            weekend: {
                title: "周末活动",
                content: `星期六早上，天气很好。\n\n我们全家去动物园。我看到很多动物：老虎、大象和猴子。\n\n猴子很可爱，会爬树。我们在动物园野餐。\n\n这是一个快乐的周末。`
            },
            festival: {
                title: "开斋节",
                content: `今天是开斋节。\n\n早上，我们穿新衣服去清真寺。回家后，家人一起吃饭。\n\n我们吃椰浆饭和仁当鸡。亲戚朋友来我们家拜访。\n\n大家说"开斋节快乐"。`
            },
            animal: {
                title: "我的宠物",
                content: `我有一只可爱的小猫。\n\n它的名字叫咪咪。咪咪是白色的，有一双蓝色的大眼睛。\n\n每天早上，咪咪叫我起床。放学后，我和咪咪一起玩。\n\n咪咪是我的好朋友。`
            }
        };
        
        // 初始化写作工具
        function initWritingTools() {
            // 更新字数统计
            updateWordCount();
            
            // 生成词语建议
            refreshWordSuggestions();
            
            // 加载已保存的故事
            loadSavedStories();
            
            // 添加编辑器事件监听
            const editor = document.getElementById('storyEditor');
            const titleInput = document.getElementById('storyTitle');
            
            editor.addEventListener('input', updateWordCount);
            titleInput.addEventListener('input', function() {
                // 限制标题长度
                if (this.value.length > 50) {
                    this.value = this.value.substring(0, 50);
                }
            });
            
            // 自动保存草稿
            setInterval(autoSaveDraft, 30000); // 每30秒自动保存
            
            // 加载草稿
            loadDraft();
        }
        
        // 更新字数统计
        function updateWordCount() {
            const editor = document.getElementById('storyEditor');
            const text = editor.value;
            
            // 计算中文字数（包括标点）
            const chineseChars = text.match(/[\u4e00-\u9fa5]/g) || [];
            const punctuation = text.match(/[，。！？；：""'']/g) || [];
            const wordCount = chineseChars.length + punctuation.length;
            
            document.getElementById('wordCount').textContent = wordCount + ' 字';
            
            // 保存草稿
            saveDraft();
        }
        
        // 刷新词语建议
        function refreshWordSuggestions() {
            const suggestionsContainer = document.getElementById('wordSuggestions');
            suggestionsContainer.innerHTML = '';
            
            // 随机选择12个词语
            const shuffled = [...wordSuggestions].sort(() => Math.random() - 0.5).slice(0, 12);
            
            shuffled.forEach(word => {
                const wordElement = document.createElement('div');
                wordElement.className = 'word-suggestion';
                wordElement.textContent = word;
                wordElement.onclick = () => insertWord(word);
                suggestionsContainer.appendChild(wordElement);
            });
        }
        
        // 插入词语到编辑器
        function insertWord(word) {
            const editor = document.getElementById('storyEditor');
            const cursorPos = editor.selectionStart;
            const textBefore = editor.value.substring(0, cursorPos);
            const textAfter = editor.value.substring(cursorPos);
            
            editor.value = textBefore + word + textAfter;
            
            // 移动光标到插入位置之后
            editor.selectionStart = editor.selectionEnd = cursorPos + word.length;
            
            // 聚焦编辑器
            editor.focus();
            
            // 更新字数
            updateWordCount();
            
            // 播放音效
            playInsertSound();
        }
        
        // 使用模板
        function useTemplate(templateKey) {
            if (confirm('使用模板会替换当前的内容，确定要继续吗？')) {
                const template = storyTemplates[templateKey];
                if (template) {
                    document.getElementById('storyTitle').value = template.title;
                    document.getElementById('storyEditor').value = template.content;
                    updateWordCount();
                    
                    // 显示成功消息
                    showMessage(`已加载"${template.title}"模板！`);
                }
            }
        }
        
        // 保存故事
        function saveStory() {
            const title = document.getElementById('storyTitle').value.trim();
            const content = document.getElementById('storyEditor').value.trim();
            
            if (!title) {
                alert('请先输入故事标题！');
                document.getElementById('storyTitle').focus();
                return;
            }
            
            if (!content) {
                alert('故事内容不能为空！');
                document.getElementById('storyEditor').focus();
                return;
            }
            
            // 创建故事对象
            const story = {
                id: Date.now(),
                title: title,
                content: content,
                wordCount: countChineseWords(content),
                date: new Date().toLocaleString('zh-CN'),
                timestamp: new Date().toISOString()
            };
            
            // 保存到本地存储
            saveStoryToStorage(story);
            
            // 显示成功消息
            showSaveSuccess();
            
            // 清除草稿
            clearDraft();
            
            // 重新加载故事列表
            loadSavedStories();
            
            // 标记第四关完成
            localStorage.setItem('level4_completed', 'true');
        }
        
        // 计算中文字数
        function countChineseWords(text) {
            const chineseChars = text.match(/[\u4e00-\u9fa5]/g) || [];
            const punctuation = text.match(/[，。！？；：""'']/g) || [];
            return chineseChars.length + punctuation.length;
        }
        
        // 保存故事到本地存储
        function saveStoryToStorage(story) {
            // 获取已保存的故事
            const savedStories = JSON.parse(localStorage.getItem('saved_stories') || '[]');
            
            // 添加新故事
            savedStories.push(story);
            
            // 保存回本地存储
            localStorage.setItem('saved_stories', JSON.stringify(savedStories));
        }
        
        // 显示保存成功消息
        function showSaveSuccess() {
            const saveSuccess = document.getElementById('saveSuccess');
            saveSuccess.style.display = 'block';
            
            // 3秒后隐藏
            setTimeout(() => {
                saveSuccess.style.display = 'none';
            }, 3000);
        }
        
        // 预览故事
        function previewStory() {
            const title = document.getElementById('storyTitle').value.trim() || '未命名故事';
            const content = document.getElementById('storyEditor').value.trim();
            
            if (!content) {
                alert('请先输入故事内容！');
                return;
            }
            
            // 显示预览
            document.getElementById('previewTitle').textContent = title;
            document.getElementById('previewContent').textContent = content;
            
            // 切换到预览视图
            document.getElementById('writingWorkspace').style.display = 'none';
            document.getElementById('storyPreview').style.display = 'block';
        }
        
        // 隐藏预览
        function hidePreview() {
            document.getElementById('writingWorkspace').style.display = 'block';
            document.getElementById('storyPreview').style.display = 'none';
        }
        
        // 清空故事
        function clearStory() {
            if (confirm('确定要清空当前的故事吗？')) {
                document.getElementById('storyTitle').value = '';
                document.getElementById('storyEditor').value = '';
                updateWordCount();
                clearDraft();
            }
        }
        
        // 打印故事
        function printStory() {
            const title = document.getElementById('storyTitle').value.trim() || '我的故事';
            const content = document.getElementById('storyEditor').value.trim();
            
            if (!content) {
                alert('请先输入故事内容！');
                return;
            }
            
            // 创建打印内容
            const printContent = `
                <!DOCTYPE html>
                <html>
                <head>
                    <title>${title}</title>
                    <style>
                        body { font-family: 'Microsoft YaHei', sans-serif; padding: 40px; line-height: 1.8; }
                        .print-header { text-align: center; margin-bottom: 40px; }
                        .print-title { font-size: 32px; font-weight: bold; margin-bottom: 20px; }
                        .print-date { color: #666; font-size: 16px; margin-bottom: 40px; }
                        .print-content { font-size: 18px; white-space: pre-wrap; }
                        .print-footer { margin-top: 60px; text-align: center; color: #666; font-size: 14px; }
                        @media print {
                            body { padding: 20px; }
                        }
                    </style>
                </head>
                <body>
                    <div class="print-header">
                        <div class="print-title">${title}</div>
                        <div class="print-date">作者：${localStorage.getItem('studentName') || '学生'} | 日期：${new Date().toLocaleDateString('zh-CN')}</div>
                    </div>
                    <div class="print-content">${content}</div>
                    <div class="print-footer">
                        创作于"华语写作探险岛"游戏
                    </div>
                </body>
                </html>
            `;
            
            // 打开打印窗口
            const printWindow = window.open('', '_blank');
            printWindow.document.write(printContent);
            printWindow.document.close();
            
            // 延迟打印以确保内容加载完成
            setTimeout(() => {
                printWindow.print();
            }, 500);
        }
        
        // 切换画廊视图
        function toggleGallery() {
            const workspace = document.getElementById('writingWorkspace');
            const gallery = document.getElementById('storyGallery');
            
            if (workspace.style.display !== 'none') {
                // 切换到画廊
                workspace.style.display = 'none';
                gallery.style.display = 'block';
                loadSavedStories();
            } else {
                // 切换回写作
                workspace.style.display = 'block';
                gallery.style.display = 'none';
            }
        }
        
        // 加载已保存的故事
        function loadSavedStories() {
            const galleryContent = document.getElementById('galleryContent');
            
            // 获取已保存的故事
            const savedStories = JSON.parse(localStorage.getItem('saved_stories') || '[]');
            
            if (savedStories.length === 0) {
                galleryContent.innerHTML = `
                    <div class="empty-gallery">
                        <i class="fas fa-book" style="font-size: 48px; margin-bottom: 20px;"></i>
                        <p>还没有保存的故事</p>
                        <p>快去创作你的第一个故事吧！</p>
                    </div>
                `;
                return;
            }
            
            // 按时间倒序排列
            savedStories.sort((a, b) => b.timestamp.localeCompare(a.timestamp));
            
            // 生成故事卡片
            galleryContent.innerHTML = '';
            savedStories.forEach(story => {
                const storyCard = document.createElement('div');
                storyCard.className = 'saved-story';
                storyCard.innerHTML = `
                    <div class="story-title">
                        <i class="fas fa-book"></i> ${story.title}
                    </div>
                    <div class="story-date">
                        <i class="far fa-calendar"></i> ${story.date} | <i class="fas fa-font"></i> ${story.wordCount}字
                    </div>
                    <div class="story-excerpt">
                        ${story.content.substring(0, 100)}...
                    </div>
                    <div class="story-actions">
                        <button class="action-button view-button" onclick="viewStory(${story.id})">
                            <i class="fas fa-eye"></i> 查看
                        </button>
                        <button class="action-button delete-button" onclick="deleteStory(${story.id})">
                            <i class="fas fa-trash-alt"></i> 删除
                        </button>
                    </div>
                `;
                galleryContent.appendChild(storyCard);
            });
        }
        
        // 查看故事
        function viewStory(storyId) {
            const savedStories = JSON.parse(localStorage.getItem('saved_stories') || '[]');
            const story = savedStories.find(s => s.id === storyId);
            
            if (story) {
                document.getElementById('modalTitle').textContent = story.title;
                document.getElementById('modalDate').textContent = `保存时间：${story.date} | 字数：${story.wordCount}字`;
                document.getElementById('modalStory').textContent = story.content;
                document.getElementById('storyModal').style.display = 'flex';
            }
        }
        
        // 关闭模态框
        function closeModal() {
            document.getElementById('storyModal').style.display = 'none';
        }
        
        // 删除故事
        function deleteStory(storyId) {
            if (confirm('确定要删除这个故事吗？这个操作不能撤销。')) {
                const savedStories = JSON.parse(localStorage.getItem('saved_stories') || '[]');
                const updatedStories = savedStories.filter(s => s.id !== storyId);
                localStorage.setItem('saved_stories', JSON.stringify(updatedStories));
                loadSavedStories();
            }
        }
        
        // 删除所有故事
        function deleteAllStories() {
            if (confirm('确定要删除所有保存的故事吗？这个操作不能撤销。')) {
                if (confirm('你真的确定吗？所有故事都会被永久删除！')) {
                    localStorage.removeItem('saved_stories');
                    loadSavedStories();
                }
            }
        }
        
        // 保存草稿
        function saveDraft() {
            const draft = {
                title: document.getElementById('storyTitle').value,
                content: document.getElementById('storyEditor').value,
                timestamp: new Date().toISOString()
            };
            localStorage.setItem('story_draft', JSON.stringify(draft));
        }
        
        // 自动保存草稿
        function autoSaveDraft() {
            const title = document.getElementById('storyTitle').value;
            const content = document.getElementById('storyEditor').value;
            
            if (title || content) {
                saveDraft();
                console.log('草稿已自动保存');
            }
        }
        
        // 加载草稿
        function loadDraft() {
            const draft = JSON.parse(localStorage.getItem('story_draft') || 'null');
            
            if (draft) {
                const now = new Date();
                const draftTime = new Date(draft.timestamp);
                const hoursDiff = (now - draftTime) / (1000 * 60 * 60);
                
                // 只加载24小时内的草稿
                if (hoursDiff < 24 && (draft.title || draft.content)) {
                    if (confirm('发现未保存的草稿，是否加载？')) {
                        document.getElementById('storyTitle').value = draft.title || '';
                        document.getElementById('storyEditor').value = draft.content || '';
                        updateWordCount();
                    }
                }
            }
        }
        
        // 清除草稿
        function clearDraft() {
            localStorage.removeItem('story_draft');
        }
        
        // 显示消息
        function showMessage(message) {
            const messageDiv = document.createElement('div');
            messageDiv.style.cssText = `
                position: fixed;
                top: 20px;
                right: 20px;
                background: #4ECDC4;
                color: white;
                padding: 15px 25px;
                border-radius: 10px;
                box-shadow: 0 5px 15px rgba(0,0,0,0.2);
                z-index: 9999;
                animation: fadeInOut 3s ease;
            `;
            messageDiv.textContent = message;
            
            document.body.appendChild(messageDiv);
            
            setTimeout(() => {
                if (messageDiv.parentNode) {
                    messageDiv.parentNode.removeChild(messageDiv);
                }
            }, 3000);
        }
        
        // 播放音效
        function playInsertSound() {
            try {
                const audioContext = new (window.AudioContext || window.webkitAudioContext)();
                const oscillator = audioContext.createOscillator();
                const gainNode = audioContext.createGain();
                
                oscillator.connect(gainNode);
                gainNode.connect(audioContext.destination);
                
                oscillator.frequency.value = 523.25;
                oscillator.type = 'sine';
                
                gainNode.gain.setValueAtTime(0.05, audioContext.currentTime);
                gainNode.gain.exponentialRampToValueAtTime(0.01, audioContext.currentTime + 0.2);
                
                oscillator.start(audioContext.currentTime);
                oscillator.stop(audioContext.currentTime + 0.2);
            } catch (e) {
                // 如果音频不支持，静默失败
            }
        }
        
        // 页面加载时初始化
        window.onload = function() {
            initWritingTools();
            
            // 添加键盘快捷键支持
            document.addEventListener('keydown', function(e) {
                if (e.key === 'Escape') {
                    if (document.getElementById('storyModal').style.display === 'flex') {
                        closeModal();
                    } else if (document.getElementById('storyPreview').style.display === 'block') {
                        hidePreview();
                    } else if (document.getElementById('storyGallery').style.display === 'block') {
                        toggleGallery();
                    } else {
                        window.location.href = 'index.html';
                    }
                }
                if (e.ctrlKey && e.key === 's') {
                    e.preventDefault();
                    saveStory();
                }
                if (e.ctrlKey && e.key === 'p') {
                    e.preventDefault();
                    previewStory();
                }
            });
        };
    </script>
</body>
</html>`,

            // 7. 教师页面
            "teacher.html": `<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>教师管理 - 华语写作探险岛</title>
    <link rel="stylesheet" href="styles.css">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        .teacher-container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px;
        }
        
        .teacher-header {
            background: linear-gradient(135deg, #2c3e50 0%, #1a252f 100%);
            color: white;
            padding: 30px;
            border-radius: 20px;
            margin-bottom: 30px;
            text-align: center;
        }
        
        .back-button {
            position: absolute;
            top: 20px;
            left: 20px;
            background: white;
            color: #333;
            text-decoration: none;
            padding: 10px 20px;
            border-radius: 25px;
            display: flex;
            align-items: center;
            gap: 8px;
            font-weight: 600;
            box-shadow: 0 3px 10px rgba(0,0,0,0.1);
        }
        
        .teacher-panel {
            background: white;
            border-radius: 20px;
            padding: 30px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            margin-bottom: 30px;
        }
        
        .teacher-tabs {
            display: flex;
            gap: 10px;
            margin-bottom: 30px;
            flex-wrap: wrap;
        }
        
        .tab-button {
            background: #f0f0f0;
            border: none;
            padding: 12px 25px;
            border-radius: 10px;
            cursor: pointer;
            font-weight: 600;
            color: #666;
            transition: all 0.3s;
        }
        
        .tab-button.active {
            background: linear-gradient(135deg, #4ECDC4 0%, #44A08D 100%);
            color: white;
        }
        
        .tab-button:hover:not(.active) {
            background: #e0e0e0;
        }
        
        .tab-content {
            display: none;
        }
        
        .tab-content.active {
            display: block;
            animation: fadeIn 0.5s ease;
        }
        
        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 20px;
            margin-bottom: 30px;
        }
        
        .stat-card {
            background: #f8f9fa;
            padding: 25px;
            border-radius: 15px;
            text-align: center;
            transition: transform 0.3s;
        }
        
        .stat-card:hover {
            transform: translateY(-5px);
            background: white;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
        }
        
        .stat-value {
            font-size: 36px;
            font-weight: bold;
            color: #4ECDC4;
            margin-bottom: 10px;
        }
        
        .stat-label {
            color: #7f8c8d;
            font-size: 14px;
        }
        
        .student-list {
            margin-top: 30px;
        }
        
        .student-table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 20px;
        }
        
        .student-table th {
            background: #4ECDC4;
            color: white;
            padding: 15px;
            text-align: left;
        }
        
        .student-table td {
            padding: 15px;
            border-bottom: 1px solid #eee;
        }
        
        .student-table tr:hover {
            background: #f8f9fa;
        }
        
        .progress-cell {
            min-width: 150px;
        }
        
        .mini-progress {
            height: 10px;
            background: #f0f0f0;
            border-radius: 5px;
            overflow: hidden;
            margin-top: 5px;
        }
        
        .mini-progress-fill {
            height: 100%;
            background: linear-gradient(90deg, #4ECDC4, #44A08D);
            border-radius: 5px;
        }
        
        .game-config {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 25px;
        }
        
        .config-card {
            background: #f8f9fa;
            padding: 25px;
            border-radius: 15px;
        }
        
        .config-title {
            color: #2c3e50;
            margin-bottom: 15px;
            display: flex;
            align-items: center;
            gap: 10px;
        }
        
        .config-actions {
            margin-top: 20px;
            display: flex;
            gap: 10px;
        }
        
        .action-button {
            background: linear-gradient(135deg, #4ECDC4 0%, #44A08D 100%);
            color: white;
            border: none;
            padding: 10px 20px;
            border-radius: 10px;
            cursor: pointer;
            font-weight: 600;
            transition: transform 0.3s;
            flex: 1;
        }
        
        .action-button:hover {
            transform: translateY(-2px);
        }
        
        .action-button.danger {
            background: linear-gradient(135deg, #FF6B6B 0%, #FF9E6D 100%);
        }
        
        .action-button.warning {
            background: linear-gradient(135deg, #FFD166 0%, #FFB347 100%);
            color: #333;
        }
        
        .resources-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 25px;
        }
        
        .resource-card {
            background: white;
            border-radius: 15px;
            padding: 25px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
            transition: transform 0.3s;
        }
        
        .resource-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 25px rgba(0,0,0,0.15);
        }
        
        .resource-icon {
            font-size: 36px;
            color: #4ECDC4;
            margin-bottom: 15px;
        }
        
        .resource-title {
            color: #2c3e50;
            margin-bottom: 10px;
        }
        
        .resource-description {
            color: #7f8c8d;
            margin-bottom: 20px;
            line-height: 1.6;
        }
        
        .resource-link {
            display: inline-block;
            background: #4ECDC4;
            color: white;
            padding: 8px 15px;
            border-radius: 8px;
            text-decoration: none;
            font-weight: 600;
            transition: background 0.3s;
        }
        
        .resource-link:hover {
            background: #45B7AF;
        }
        
        .export-section {
            background: #FFF9C4;
            padding: 25px;
            border-radius: 15px;
            margin-top: 30px;
        }
        
        .export-format {
            display: flex;
            gap: 15px;
            margin-top: 20px;
            flex-wrap: wrap;
        }
        
        .format-button {
            background: white;
            border: 2px solid #4ECDC4;
            color: #4ECDC4;
            padding: 10px 20px;
            border-radius: 10px;
            cursor: pointer;
            font-weight: 600;
            transition: all 0.3s;
        }
        
        .format-button:hover {
            background: #4ECDC4;
            color: white;
        }
        
        .teacher-tips {
            background: #E3F2FD;
            padding: 25px;
            border-radius: 15px;
            margin-top: 30px;
            border-left: 5px solid #2196F3;
        }
        
        .tip-item {
            margin-bottom: 15px;
            padding-left: 20px;
            position: relative;
        }
        
        .tip-item:before {
            content: "💡";
            position: absolute;
            left: 0;
        }
        
        .empty-state {
            text-align: center;
            padding: 40px;
            color: #95a5a6;
        }
        
        .empty-state i {
            font-size: 48px;
            margin-bottom: 20px;
            color: #bdc3c7;
        }
        
        .search-box {
            width: 100%;
            padding: 15px;
            border: 2px solid #e0e0e0;
            border-radius: 10px;
            font-size: 16px;
            margin-bottom: 20px;
        }
        
        .search-box:focus {
            border-color: #4ECDC4;
            outline: none;
        }
        
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }
    </style>
</head>
<body>
    <a href="index.html" class="back-button">
        <i class="fas fa-arrow-left"></i> 返回游戏
    </a>
    
    <div class="teacher-container">
        <div class="teacher-header">
            <h1><i class="fas fa-chalkboard-teacher"></i> 教师管理面板</h1>
            <p>华语写作探险岛 - 三年级华语教学工具</p>
            <div style="margin-top: 15px; font-size: 14px; opacity: 0.9;">
                最后更新：<span id="lastUpdateTime"></span>
            </div>
        </div>
        
        <div class="teacher-panel">
            <div class="teacher-tabs">
                <button class="tab-button active" onclick="switchTab('overview')">
                    <i class="fas fa-tachometer-alt"></i> 总览
                </button>
                <button class="tab-button" onclick="switchTab('students')">
                    <i class="fas fa-users"></i> 学生进度
                </button>
                <button class="tab-button" onclick="switchTab('games')">
                    <i class="fas fa-gamepad"></i> 游戏管理
                </button>
                <button class="tab-button" onclick="switchTab('resources')">
                    <i class="fas fa-book"></i> 教学资源
                </button>
                <button class="tab-button" onclick="switchTab('settings')">
                    <i class="fas fa-cog"></i> 设置
                </button>
            </div>
            
            <!-- 总览标签 -->
            <div class="tab-content active" id="overviewTab">
                <h2><i class="fas fa-chart-bar"></i> 游戏使用总览</h2>
                
                <div class="stats-grid">
                    <div class="stat-card">
                        <div class="stat-value" id="totalStudents">0</div>
                        <div class="stat-label">使用学生数</div>
                    </div>
                    <div class="stat-card">
                        <div class="stat-value" id="totalWordsCollected">0</div>
                        <div class="stat-label">词语收集总数</div>
                    </div>
                    <div class="stat-card">
                        <div class="stat-value" id="totalStoriesWritten">0</div>
                        <div class="stat-label">故事创作总数</div>
                    </div>
                    <div class="stat-card">
                        <div class="stat-value" id="completionRate">0%</div>
                        <div class="stat-label">游戏完成率</div>
                    </div>
                </div>
                
                <div class="teacher-tips">
                    <h3><i class="fas fa-lightbulb"></i> 教师提示：</h3>
                    <div class="tip-item">鼓励学生每天完成一个关卡，保持学习连续性</div>
                    <div class="tip-item">对于马来同学，可以先让他们用马来文思考，再翻译成华语</div>
                    <div class="tip-item">使用"学生进度"标签跟踪每个学生的学习情况</div>
                    <div class="tip-item">在"教学资源"标签中下载额外的练习材料</div>
                    <div class="tip-item">定期导出学生数据备份，以防数据丢失</div>
                </div>
                
                <div class="export-section">
                    <h3><i class="fas fa-download"></i> 数据导出</h3>
                    <p>导出学生进度数据用于教学分析和家长会：</p>
                    <div class="export-format">
                        <button class="format-button" onclick="exportData('csv')">
                            <i class="fas fa-file-csv"></i> CSV格式
                        </button>
                        <button class="format-button" onclick="exportData('pdf')">
                            <i class="fas fa-file-pdf"></i> PDF报告
                        </button>
                        <button class="format-button" onclick="exportData('print')">
                            <i class="fas fa-print"></i> 直接打印
                        </button>
                    </div>
                </div>
            </div>
            
            <!-- 学生进度标签 -->
            <div class="tab-content" id="studentsTab">
                <h2><i class="fas fa-users"></i> 学生进度管理</h2>
                
                <input type="text" class="search-box" id="studentSearch" placeholder="搜索学生姓名..." onkeyup="searchStudents()">
                
                <div class="student-list">
                    <table class="student-table" id="studentTable">
                        <thead>
                            <tr>
                                <th>学生姓名</th>
                                <th>班级</th>
                                <th>词语收集岛</th>
                                <th>句子建造厂</th>
                                <th>故事拼图城</th>
                                <th>我的故事屋</th>
                                <th>总进度</th>
                            </tr>
                        </thead>
                        <tbody id="studentTableBody">
                            <!-- 学生数据会动态生成 -->
                        </tbody>
                    </table>
                </div>
                
                <div class="empty-state" id="noStudentsMessage" style="display: none;">
                    <i class="fas fa-user-graduate"></i>
                    <h3>暂无学生数据</h3>
                    <p>还没有学生使用这个游戏</p>
                    <p>让学生登录游戏并开始学习</p>
                </div>
            </div>
            
            <!-- 游戏管理标签 -->
            <div class="tab-content" id="gamesTab">
                <h2><i class="fas fa-gamepad"></i> 游戏设置与管理</h2>
                
                <div class="game-config">
                    <div class="config-card">
                        <h3 class="config-title"><i class="fas fa-gem"></i> 词语收集岛</h3>
                        <p>设置第一关的难度和目标：</p>
                        <div style="margin-top: 15px;">
                            <label>目标词语数量：</label>
                            <input type="number" id="vocabTarget" value="20" min="10" max="50" style="width: 80px; padding: 8px; border: 2px solid #e0e0e0; border-radius: 5px; margin-left: 10px;">
                        </div>
                        <div class="config-actions">
                            <button class="action-button" onclick="updateGameConfig('vocab')">
                                更新设置
                            </button>
                        </div>
                    </div>
                    
                    <div class="config-card">
                        <h3 class="config-title"><i class="fas fa-puzzle-piece"></i> 句子建造厂</h3>
                        <p>设置第二关的难度：</p>
                        <div style="margin-top: 15px;">
                            <label>目标句子数量：</label>
                            <input type="number" id="sentenceTarget" value="10" min="5" max="20" style="width: 80px; padding: 8px; border: 2px solid #e0e0e0; border-radius: 5px; margin-left: 10px;">
                        </div>
                        <div class="config-actions">
                            <button class="action-button" onclick="updateGameConfig('sentence')">
                                更新设置
                            </button>
                        </div>
                    </div>
                    
                    <div class="config-card">
                        <h3 class="config-title"><i class="fas fa-shapes"></i> 故事拼图城</h3>
                        <p>设置第三关的故事难度：</p>
                        <div style="margin-top: 15px;">
                            <label>目标故事数量：</label>
                            <input type="number" id="storyTarget" value="3" min="2" max="5" style="width: 80px; padding: 8px; border: 2px solid #e0e0e0; border-radius: 5px; margin-left: 10px;">
                        </div>
                        <div class="config-actions">
                            <button class="action-button" onclick="updateGameConfig('story')">
                                更新设置
                            </button>
                        </div>
                    </div>
                </div>
                
                <div class="config-actions" style="margin-top: 30px; justify-content: center;">
                    <button class="action-button warning" onclick="resetAllGames()">
                        <i class="fas fa-redo"></i> 重置所有游戏数据
                    </button>
                    <button class="action-button danger" onclick="clearAllData()">
                        <i class="fas fa-trash-alt"></i> 清除所有学生数据
                    </button>
                </div>
            </div>
            
            <!-- 教学资源标签 -->
            <div class="tab-content" id="resourcesTab">
                <h2><i class="fas fa-book"></i> 教学资源与材料</h2>
                
                <div class="resources-grid">
                    <div class="resource-card">
                        <div class="resource-icon">
                            <i class="fas fa-file-word"></i>
                        </div>
                        <h3 class="resource-title">词语练习工作表</h3>
                        <p class="resource-description">
                            包含所有游戏中的词语，带有拼音和马来文翻译。可以打印出来供学生课堂练习使用。
                        </p>
                        <a href="#" class="resource-link" onclick="downloadWorksheet()">
                            <i class="fas fa-download"></i> 下载PDF
                        </a>
                    </div>
                    
                    <div class="resource-card">
                        <div class="resource-icon">
                            <i class="fas fa-sitemap"></i>
                        </div>
                        <h3 class="resource-title">句子结构图</h3>
                        <p class="resource-description">
                            华语句子结构视觉化图表，帮助学生理解句子组成。适合课堂讲解和小组活动。
                        </p>
                        <a href="#" class="resource-link" onclick="downloadStructureChart()">
                            <i class="fas fa-download"></i> 下载图表
                        </a>
                    </div>
                    
                    <div class="resource-card">
                        <div class="resource-icon">
                            <i class="fas fa-clipboard-list"></i>
                        </div>
                        <h3 class="resource-title">教学指南</h3>
                        <p class="resource-description">
                            详细的教学指南，包含每节课的教学目标、活动建议和评估方法。
                        </p>
                        <a href="#" class="resource-link" onclick="downloadTeacherGuide()">
                            <i class="fas fa-download"></i> 下载指南
                        </a>
                    </div>
                    
                    <div class="resource-card">
                        <div class="resource-icon">
                            <i class="fas fa-star"></i>
                        </div>
                        <h3 class="resource-title">奖励证书</h3>
                        <p class="resource-description">
                            可打印的奖励证书，用于表扬完成游戏的学生。有不同等级和成就的证书。
                        </p>
                        <a href="#" class="resource-link" onclick="downloadCertificates()">
                            <i class="fas fa-download"></i> 下载证书
                        </a>
                    </div>
                </div>
                
                <div class="teacher-tips">
                    <h3><i class="fas fa-info-circle"></i> 资源使用建议：</h3>
                    <div class="tip-item">在开始游戏前，先使用词语练习工作表预热</div>
                    <div class="tip-item">结合句子结构图讲解第二关的游戏规则</div>
                    <div class="tip-item">按照教学指南的课时安排进行教学</div>
                    <div class="tip-item">游戏完成后颁发奖励证书激励学生</div>
                </div>
            </div>
            
            <!-- 设置标签 -->
            <div class="tab-content" id="settingsTab">
                <h2><i class="fas fa-cog"></i> 系统设置</h2>
                
                <div class="game-config">
                    <div class="config-card">
                        <h3 class="config-title"><i class="fas fa-language"></i> 语言设置</h3>
                        <div style="margin-top: 15px;">
                            <label>默认帮助语言：</label>
                            <select id="defaultLanguage" style="padding: 8px; border: 2px solid #e0e0e0; border-radius: 5px; margin-left: 10px;">
                                <option value="zh">中文</option>
                                <option value="zh-malay">中文+马来文</option>
                            </select>
                        </div>
                        <div style="margin-top: 10px;">
                            <label>显示拼音：</label>
                            <input type="checkbox" id="showPinyin" checked style="margin-left: 10px;">
                        </div>
                        <div class="config-actions">
                            <button class="action-button" onclick="saveLanguageSettings()">
                                保存语言设置
                            </button>
                        </div>
                    </div>
                    
                    <div class="config-card">
                        <h3 class="config-title"><i class="fas fa-user-lock"></i> 访问控制</h3>
                        <div style="margin-top: 15px;">
                            <label>教师密码：</label>
                            <input type="password" id="teacherPassword" placeholder="设置教师密码" style="padding: 8px; border: 2px solid #e0e0e0; border-radius: 5px; margin-left: 10px; width: 150px;">
                        </div>
                        <div style="margin-top: 10px;">
                            <label>需要登录才能玩游戏：</label>
                            <input type="checkbox" id="requireLogin" checked style="margin-left: 10px;">
                        </div>
                        <div class="config-actions">
                            <button class="action-button" onclick="saveAccessSettings()">
                                保存访问设置
                            </button>
                        </div>
                    </div>
                    
                    <div class="config-card">
                        <h3 class="config-title"><i class="fas fa-database"></i> 数据管理</h3>
                        <p>备份和恢复游戏数据：</p>
                        <div class="config-actions">
                            <button class="action-button" onclick="backupData()">
                                <i class="fas fa-save"></i> 备份数据
                            </button>
                            <button class="action-button" onclick="restoreData()">
                                <i class="fas fa-upload"></i> 恢复数据
                            </button>
                        </div>
                        <div style="margin-top: 15px; color: #666; font-size: 14px;">
                            最后备份：<span id="lastBackupTime">从未备份</span>
                        </div>
                    </div>
                </div>
                
                <div class="teacher-tips">
                    <h3><i class="fas fa-exclamation-triangle"></i> 重要提醒：</h3>
                    <div class="tip-item">定期备份数据，以防浏览器缓存被清除</div>
                    <div class="tip-item">设置教师密码防止学生修改游戏设置</div>
                    <div class="tip-item">建议开启登录要求以跟踪学生进度</div>
                    <div class="tip-item">游戏设置更改会影响所有学生</div>
                </div>
            </div>
        </div>
    </div>
    
    <script>
        // 教师管理功能
        const TeacherManager = {
            // 初始化
            init() {
                this.updateLastUpdateTime();
                this.loadStats();
                this.loadStudents();
                this.loadSettings();
                
                // 设置定时刷新
                setInterval(() => {
                    this.updateLastUpdateTime();
                }, 60000); // 每分钟更新一次时间
            },
            
            // 更新最后更新时间
            updateLastUpdateTime() {
                const now = new Date();
                const timeString = now.toLocaleString('zh-CN', {
                    year: 'numeric',
                    month: '2-digit',
                    day: '2-digit',
                    hour: '2-digit',
                    minute: '2-digit',
                    second: '2-digit'
                });
                document.getElementById('lastUpdateTime').textContent = timeString;
            },
            
            // 加载统计数据
            loadStats() {
                // 模拟数据 - 在实际应用中，这里会从数据库或本地存储读取真实数据
                const totalStudents = this.countStudents();
                const totalWords = this.calculateTotalWords();
                const totalStories = this.countStories();
                const completionRate = this.calculateCompletionRate();
                
                document.getElementById('totalStudents').textContent = totalStudents;
                document.getElementById('totalWordsCollected').textContent = totalWords;
                document.getElementById('totalStoriesWritten').textContent = totalStories;
                document.getElementById('completionRate').textContent = completionRate + '%';
            },
            
            // 计算学生数量
            countStudents() {
                // 从本地存储获取学生数据
                const students = JSON.parse(localStorage.getItem('game_students') || '[]');
                return students.length;
            },
            
            // 计算词语总数
            calculateTotalWords() {
                // 模拟数据
                return Math.floor(Math.random() * 500) + 100;
            },
            
            // 计算故事总数
            countStories() {
                const stories = JSON.parse(localStorage.getItem('saved_stories') || '[]');
                return stories.length;
            },
            
            // 计算完成率
            calculateCompletionRate() {
                // 模拟数据
                return Math.floor(Math.random() * 30) + 50; // 50-80%
            },
            
            // 加载学生数据
            loadStudents() {
                const tableBody = document.getElementById('studentTableBody');
                const noStudentsMessage = document.getElementById('noStudentsMessage');
                
                // 获取学生数据（模拟）
                const students = this.getStudentData();
                
                if (students.length === 0) {
                    tableBody.innerHTML = '';
                    noStudentsMessage.style.display = 'block';
                    return;
                }
                
                noStudentsMessage.style.display = 'none';
                tableBody.innerHTML = '';
                
                students.forEach(student => {
                    const row = document.createElement('tr');
                    
                    // 计算每个关卡的进度
                    const level1Progress = Math.min(student.level1 || 0, 20);
                    const level2Progress = Math.min(student.level2 || 0, 10);
                    const level3Progress = Math.min(student.level3 || 0, 3);
                    const level4Progress = student.level4 || 0;
                    
                    // 计算总进度
                    const totalProgress = ((level1Progress / 20) * 25) + 
                                         ((level2Progress / 10) * 25) + 
                                         ((level3Progress / 3) * 25) + 
                                         (level4Progress * 25);
                    
                    row.innerHTML = `
                        <td>${student.name}</td>
                        <td>${student.class}</td>
                        <td class="progress-cell">
                            ${level1Progress}/20
                            <div class="mini-progress">
                                <div class="mini-progress-fill" style="width: ${(level1Progress / 20) * 100}%"></div>
                            </div>
                        </td>
                        <td class="progress-cell">
                            ${level2Progress}/10
                            <div class="mini-progress">
                                <div class="mini-progress-fill" style="width: ${(level2Progress / 10) * 100}%"></div>
                            </div>
                        </td>
                        <td class="progress-cell">
                            ${level3Progress}/3
                            <div class="mini-progress">
                                <div class="mini-progress-fill" style="width: ${(level3Progress / 3) * 100}%"></div>
                            </div>
                        </td>
                        <td class="progress-cell">
                            ${level4Progress}/1
                            <div class="mini-progress">
                                <div class="mini-progress-fill" style="width: ${level4Progress * 100}%"></div>
                            </div>
                        </td>
                        <td class="progress-cell">
                            ${Math.round(totalProgress)}%
                            <div class="mini-progress">
                                <div class="mini-progress-fill" style="width: ${totalProgress}%"></div>
                            </div>
                        </td>
                    `;
                    
                    tableBody.appendChild(row);
                });
            },
            
            // 获取学生数据（模拟）
            getStudentData() {
                // 从本地存储获取真实数据
                const saved = localStorage.getItem('chineseWritingGame');
                if (saved) {
                    try {
                        const data = JSON.parse(saved);
                        if (data.student) {
                            return [{
                                name: data.student.name,
                                class: data.student.class,
                                level1: data.progress?.level1?.collected || 0,
                                level2: data.progress?.level2?.completed || 0,
                                level3: data.progress?.level3?.completed || 0,
                                level4: data.progress?.level4?.completed || 0
                            }];
                        }
                    } catch (e) {
                        console.error('解析学生数据失败:', e);
                    }
                }
                
                // 如果没有真实数据，返回模拟数据
                return [
                    { name: "小明", class: "3A", level1: 18, level2: 8, level3: 2, level4: 1 },
                    { name: "阿里", class: "3B", level1: 15, level2: 6, level3: 1, level4: 0 },
                    { name: "美玲", class: "3A", level1: 20, level2: 10, level3: 3, level4: 1 },
                    { name: "志强", class: "3C", level1: 12, level2: 5, level3: 1, level4: 0 },
                    { name: "苏海米", class: "3B", level1: 17, level2: 7, level3: 2, level4: 0 }
                ];
            },
            
            // 搜索学生
            searchStudents() {
                const searchTerm = document.getElementById('studentSearch').value.toLowerCase();
                const rows = document.querySelectorAll('#studentTableBody tr');
                
                rows.forEach(row => {
                    const studentName = row.cells[0].textContent.toLowerCase();
                    if (studentName.includes(searchTerm) || searchTerm === '') {
                        row.style.display = '';
                    } else {
                        row.style.display = 'none';
                    }
                });
            },
            
            // 加载设置
            loadSettings() {
                // 加载语言设置
                const languageSettings = JSON.parse(localStorage.getItem('language_settings') || '{"default": "zh", "showPinyin": true}');
                document.getElementById('defaultLanguage').value = languageSettings.default;
                document.getElementById('showPinyin').checked = languageSettings.showPinyin;
                
                // 加载访问设置
                const accessSettings = JSON.parse(localStorage.getItem('access_settings') || '{"password": "", "requireLogin": true}');
                document.getElementById('teacherPassword').value = accessSettings.password;
                document.getElementById('requireLogin').checked = accessSettings.requireLogin;
                
                // 加载游戏设置
                const gameSettings = JSON.parse(localStorage.getItem('game_settings') || '{"vocabTarget": 20, "sentenceTarget": 10, "storyTarget": 3}');
                document.getElementById('vocabTarget').value = gameSettings.vocabTarget;
                document.getElementById('sentenceTarget').value = gameSettings.sentenceTarget;
                document.getElementById('storyTarget').value = gameSettings.storyTarget;
                
                // 加载备份时间
                const lastBackup = localStorage.getItem('last_backup_time');
                if (lastBackup) {
                    document.getElementById('lastBackupTime').textContent = new Date(lastBackup).toLocaleString('zh-CN');
                }
            },
            
            // 保存语言设置
            saveLanguageSettings() {
                const languageSettings = {
                    default: document.getElementById('defaultLanguage').value,
                    showPinyin: document.getElementById('showPinyin').checked
                };
                localStorage.setItem('language_settings', JSON.stringify(languageSettings));
                this.showMessage('语言设置已保存！');
            },
            
            // 保存访问设置
            saveAccessSettings() {
                const password = document.getElementById('teacherPassword').value;
                const accessSettings = {
                    password: password,
                    requireLogin: document.getElementById('requireLogin').checked
                };
                localStorage.setItem('access_settings', JSON.stringify(accessSettings));
                this.showMessage('访问设置已保存！');
            },
            
            // 更新游戏配置
            updateGameConfig(gameType) {
                const gameSettings = JSON.parse(localStorage.getItem('game_settings') || '{"vocabTarget": 20, "sentenceTarget": 10, "storyTarget": 3}');
                
                if (gameType === 'vocab') {
                    gameSettings.vocabTarget = parseInt(document.getElementById('vocabTarget').value);
                } else if (gameType === 'sentence') {
                    gameSettings.sentenceTarget = parseInt(document.getElementById('sentenceTarget').value);
                } else if (gameType === 'story') {
                    gameSettings.storyTarget = parseInt(document.getElementById('storyTarget').value);
                }
                
                localStorage.setItem('game_settings', JSON.stringify(gameSettings));
                this.showMessage('游戏设置已更新！');
            },
            
            // 重置所有游戏数据
            resetAllGames() {
                if (confirm('确定要重置所有游戏数据吗？这不会删除学生信息，但会清除他们的游戏进度。')) {
                    // 清除游戏进度数据
                    localStorage.removeItem('vocab_game_progress');
                    localStorage.removeItem('sentence_game_progress');
                    localStorage.removeItem('story_game_progress');
                    localStorage.removeItem('level1_completed');
                    localStorage.removeItem('level2_completed');
                    localStorage.removeItem('level3_completed');
                    localStorage.removeItem('level4_completed');
                    
                    this.showMessage('所有游戏数据已重置！');
                    this.loadStats();
                    this.loadStudents();
                }
            },
            
            // 清除所有学生数据
            clearAllData() {
                if (confirm('⚠️ 警告：确定要清除所有学生数据吗？这个操作不能撤销！')) {
                    if (confirm('真的要删除所有学生数据吗？包括他们的进度和创作的故事？')) {
                        // 清除所有学生相关数据
                        localStorage.removeItem('chineseWritingGame');
                        localStorage.removeItem('saved_stories');
                        localStorage.removeItem('game_students');
                        
                        this.showMessage('所有学生数据已清除！');
                        this.loadStats();
                        this.loadStudents();
                    }
                }
            },
            
            // 导出数据
            exportData(format) {
                const students = this.getStudentData();
                
                if (students.length === 0) {
                    alert('没有学生数据可以导出！');
                    return;
                }
                
                let exportContent = '';
                
                if (format === 'csv') {
                    // CSV格式
                    exportContent = '学生姓名,班级,词语收集岛,句子建造厂,故事拼图城,我的故事屋,总进度\n';
                    students.forEach(student => {
                        const totalProgress = ((student.level1 / 20) * 25) + 
                                            ((student.level2 / 10) * 25) + 
                                            ((student.level3 / 3) * 25) + 
                                            (student.level4 * 25);
                        
                        exportContent += `${student.name},${student.class},${student.level1}/20,${student.level2}/10,${student.level3}/3,${student.level4}/1,${Math.round(totalProgress)}%\n`;
                    });
                    
                    this.downloadFile('学生进度报告.csv', exportContent, 'text/csv');
                    
                } else if (format === 'pdf') {
                    // PDF格式（模拟）
                    alert('PDF报告功能需要额外的库支持。数据已准备好，请使用打印功能生成PDF。');
                    window.print();
                    
                } else if (format === 'print') {
                    // 直接打印
                    window.print();
                }
            },
            
            // 下载文件
            downloadFile(filename, content, type) {
                const blob = new Blob([content], { type: type });
                const url = URL.createObjectURL(blob);
                const a = document.createElement('a');
                a.href = url;
                a.download = filename;
                document.body.appendChild(a);
                a.click();
                document.body.removeChild(a);
                URL.revokeObjectURL(url);
            },
            
            // 下载工作表
            downloadWorksheet() {
                const worksheetContent = `
                    华语词语练习工作表
                    ====================
                    
                    第一课：基础词语
                    1. 开心 (kāi xīn) - gembira
                    2. 伤心 (shāng xīn) - sedih
                    3. 生气 (shēng qì) - marah
                    4. 害怕 (hài pà) - takut
                    
                    第二课：家庭成员
                    1. 爸爸 (bà ba) - ayah
                    2. 妈妈 (mā ma) - ibu
                    3. 哥哥 (gē ge) - abang
                    4. 姐姐 (jiě jie) - kakak
                    
                    练习：用上面的词语造句
                    1. _________________________
                    2. _________________________
                    3. _________________________
                `;
                this.downloadFile('华语词语练习工作表.txt', worksheetContent, 'text/plain');
            },
            
            // 下载结构图
            downloadStructureChart() {
                alert('句子结构图已生成！请查看新打开的窗口。');
                const chartWindow = window.open('', '_blank');
                chartWindow.document.write(`
                    <html>
                    <head><title>句子结构图</title></head>
                    <body style="font-family: Arial; padding: 40px;">
                        <h1>华语句子结构图</h1>
                        <div style="border: 2px solid #4ECDC4; padding: 20px; margin: 20px 0; border-radius: 10px;">
                            <h3>基本句子结构：谁 + 做什么</h3>
                            <p>例子：我 吃 饭。</p>
                            <p>结构：主语 + 动词 + 宾语</p>
                        </div>
                        <div style="border: 2px solid #FFD166; padding: 20px; margin: 20px 0; border-radius: 10px;">
                            <h3>扩展句子结构：谁 + 在什么时候 + 在哪里 + 做什么</h3>
                            <p>例子：我 早上 在食堂 吃 饭。</p>
                        </div>
                        <button onclick="window.print()" style="padding: 10px 20px; background: #4ECDC4; color: white; border: none; border-radius: 5px; cursor: pointer;">打印图表</button>
                    </body>
                    </html>
                `);
                chartWindow.document.close();
            },
            
            // 下载教师指南
            downloadTeacherGuide() {
                const guideContent = `
                    华语写作探险岛 - 教师指南
                    ==========================
                    
                    教学目标：
                    1. 掌握基础华语词语
                    2. 学习建造简单句子
                    3. 理解故事结构
                    4. 创作自己的故事
                    
                    课时安排（建议）：
                    第一周：词语收集岛
                    第二周：句子建造厂
                    第三周：故事拼图城
                    第四周：我的故事屋
                    
                    评估方法：
                    1. 游戏完成度
                    2. 故事创意评分
                    3. 学习态度观察
                    
                    特殊学生支持：
                    1. 为马来同学提供双语帮助
                    2. 允许使用母语思考
                    3. 鼓励合作学习
                `;
                this.downloadFile('教师指南.txt', guideContent, 'text/plain');
            },
            
            // 下载证书
            downloadCertificates() {
                alert('奖励证书已生成！请查看新打开的窗口。');
                const certWindow = window.open('', '_blank');
                certWindow.document.write(`
                    <html>
                    <head><title>奖励证书</title></head>
                    <body style="font-family: 'Microsoft YaHei'; text-align: center; padding: 40px;">
                        <div style="border: 10px solid gold; padding: 40px; border-radius: 20px; background: #fff9e6;">
                            <h1 style="color: #d4af37;">🏆 奖励证书 🏆</h1>
                            <h2>华语写作小能手</h2>
                            <p>颁发给：___________________</p>
                            <p>在"华语写作探险岛"游戏中表现优异</p>
                            <p>成功完成所有关卡，展现了出色的华语写作能力</p>
                            <div style="margin: 40px;">
                                <p>教师签名：___________________</p>
                                <p>日期：___________________</p>
                            </div>
                            <p style="color: #666; font-size: 14px;">华语写作探险岛 - 三年级华语学习游戏</p>
                        </div>
                        <button onclick="window.print()" style="margin-top: 30px; padding: 10px 20px; background: #4ECDC4; color: white; border: none; border-radius: 5px; cursor: pointer;">打印证书</button>
                    </body>
                    </html>
                `);
                certWindow.document.close();
            },
            
            // 备份数据
            backupData() {
                const allData = {
                    students: this.getStudentData(),
                    stories: JSON.parse(localStorage.getItem('saved_stories') || '[]'),
                    gameProgress: {
                        vocab: localStorage.getItem('vocab_game_progress'),
                        sentence: localStorage.getItem('sentence_game_progress'),
                        story: localStorage.getItem('story_game_progress')
                    },
                    settings: {
                        language: localStorage.getItem('language_settings'),
                        access: localStorage.getItem('access_settings'),
                        game: localStorage.getItem('game_settings')
                    },
                    backupTime: new Date().toISOString()
                };
                
                const backupContent = JSON.stringify(allData, null, 2);
                this.downloadFile(`游戏备份_${new Date().toISOString().slice(0, 10)}.json`, backupContent, 'application/json');
                
                // 保存备份时间
                localStorage.setItem('last_backup_time', new Date().toISOString());
                document.getElementById('lastBackupTime').textContent = new Date().toLocaleString('zh-CN');
                
                this.showMessage('数据备份成功！');
            },
            
            // 恢复数据
            restoreData() {
                alert('恢复数据功能需要上传之前备份的JSON文件。请在需要时联系技术支持。');
            },
            
            // 显示消息
            showMessage(message) {
                const messageDiv = document.createElement('div');
                messageDiv.style.cssText = `
                    position: fixed;
                    top: 20px;
                    right: 20px;
                    background: #4ECDC4;
                    color: white;
                    padding: 15px 25px;
                    border-radius: 10px;
                    box-shadow: 0 5px 15px rgba(0,0,0,0.2);
                    z-index: 9999;
                    animation: fadeInOut 3s ease;
                `;
                messageDiv.textContent = message;
                
                document.body.appendChild(messageDiv);
                
                setTimeout(() => {
                    if (messageDiv.parentNode) {
                        messageDiv.parentNode.removeChild(messageDiv);
                    }
                }, 3000);
            }
        };
        
        // 切换标签页
        function switchTab(tabName) {
            // 移除所有标签的active类
            document.querySelectorAll('.tab-button').forEach(button => {
                button.classList.remove('active');
            });
            
            document.querySelectorAll('.tab-content').forEach(content => {
                content.classList.remove('active');
            });
            
            // 激活选中的标签
            document.querySelector(`.tab-button[onclick="switchTab('${tabName}')"]`).classList.add('active');
            document.getElementById(`${tabName}Tab`).classList.add('active');
        }
        
        // 页面加载时初始化教师管理
        window.onload = function() {
            TeacherManager.init();
            
            // 添加键盘快捷键支持
            document.addEventListener('keydown', function(e) {
                if (e.key === 'Escape') {
                    window.location.href = 'index.html';
                }
                if (e.ctrlKey && e.key === 's') {
                    e.preventDefault();
                    TeacherManager.backupData();
                }
            });
        };
    </script>
</body>
</html>`
        };

        async function generateZip() {
            document.getElementById('loading').style.display = 'block';
            
            try {
                const zip = new JSZip();
                
                // 添加所有文件到ZIP
                for (const [filename, content] of Object.entries(files)) {
                    zip.file(filename, content);
                }
                
                // 生成ZIP文件
                const zipContent = await zip.generateAsync({type: "blob"});
                
                // 保存文件
                saveAs(zipContent, "chinese-writing-game.zip");
                
                document.getElementById('loading').style.display = 'none';
                alert('✅ ZIP文件已生成！请检查下载文件夹。\n\n解压后双击index.html开始游戏！');
            } catch (error) {
                document.getElementById('loading').style.display = 'none';
                alert('生成ZIP文件时出错：' + error.message);
            }
        }
    </script>
</body>
</html>`
