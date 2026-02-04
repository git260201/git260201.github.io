<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>祥林嫂命运推演器 - 闯关游戏</title>
    <style>
        /* 基础重置 */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: "PingFang SC", "Microsoft YaHei", "Segoe UI", sans-serif;
            background-color: #f5f7fa;
            color: #333;
            line-height: 1.6;
            max-width: 100%;
            overflow-x: hidden;
            min-height: 100vh;
            background-image: 
                linear-gradient(135deg, #f5f7fa 0%, #e4edf5 100%);
        }
        
        /* 游戏容器 */
        .game-container {
            max-width: 1100px;
            margin: 0 auto;
            padding: 20px;
        }
        
        /* 游戏头部 */
        .game-header {
            background: linear-gradient(135deg, #2c3e50 0%, #34495e 100%);
            color: white;
            padding: 25px 30px;
            border-radius: 12px;
            margin-bottom: 25px;
            box-shadow: 0 8px 20px rgba(44, 62, 80, 0.15);
            text-align: center;
            position: relative;
            overflow: hidden;
        }
        
        .game-header::before {
            content: "";
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 4px;
            background: linear-gradient(90deg, #8e44ad, #3498db);
        }
        
        .game-title {
            font-size: 2.6rem;
            margin-bottom: 10px;
            font-weight: 700;
            letter-spacing: 1px;
            color: #fff;
            text-shadow: 1px 1px 3px rgba(0, 0, 0, 0.2);
        }
        
        .game-subtitle {
            font-size: 1.2rem;
            color: #ecf0f1;
            margin-bottom: 5px;
            font-weight: 300;
        }
        
        .game-author {
            font-size: 1rem;
            color: #bdc3c7;
            margin-top: 10px;
            font-style: italic;
        }
        
        /* 游戏信息栏 */
        .game-info-bar {
            display: flex;
            justify-content: space-between;
            background-color: white;
            border-radius: 10px;
            padding: 20px;
            margin-bottom: 25px;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
            flex-wrap: wrap;
            gap: 15px;
        }
        
        .info-item {
            display: flex;
            flex-direction: column;
            align-items: center;
            flex: 1;
            min-width: 120px;
        }
        
        .info-icon {
            width: 40px;
            height: 40px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            margin-bottom: 10px;
            font-size: 1.2rem;
            color: white;
        }
        
        .fate-icon {
            background: linear-gradient(135deg, #8e44ad, #9b59b6);
        }
        
        .attempts-icon {
            background: linear-gradient(135deg, #e74c3c, #c0392b);
        }
        
        .chapter-icon {
            background: linear-gradient(135deg, #3498db, #2980b9);
        }
        
        .progress-icon {
            background: linear-gradient(135deg, #2ecc71, #27ae60);
        }
        
        .info-label {
            font-size: 0.9rem;
            color: #7f8c8d;
            margin-bottom: 5px;
            text-transform: uppercase;
            letter-spacing: 0.5px;
        }
        
        .info-value {
            font-size: 1.5rem;
            font-weight: 700;
            color: #2c3e50;
        }
        
        /* 游戏主体布局 */
        .game-main {
            display: grid;
            grid-template-columns: 2fr 1fr;
            gap: 25px;
            margin-bottom: 30px;
        }
        
        @media (max-width: 768px) {
            .game-main {
                grid-template-columns: 1fr;
            }
        }
        
        /* 场景区域 */
        .scene-container {
            background-color: white;
            border-radius: 12px;
            padding: 30px;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
            display: flex;
            flex-direction: column;
            min-height: 500px;
        }
        
        .scene-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 25px;
            padding-bottom: 15px;
            border-bottom: 1px solid #ecf0f1;
        }
        
        .scene-title {
            font-size: 1.6rem;
            color: #2c3e50;
            font-weight: 600;
        }
        
        .scene-chapter {
            background-color: #8e44ad;
            color: white;
            padding: 6px 15px;
            border-radius: 20px;
            font-size: 0.9rem;
            font-weight: 600;
        }
        
        .scene-content {
            flex-grow: 1;
            margin-bottom: 30px;
        }
        
        .scene-text {
            font-size: 1.2rem;
            line-height: 1.8;
            color: #34495e;
            margin-bottom: 25px;
            text-align: justify;
        }
        
        .scene-text::first-letter {
            font-size: 2.2rem;
            color: #8e44ad;
            font-weight: 700;
            float: left;
            margin-right: 8px;
            line-height: 1;
            margin-top: 5px;
        }
        
        .dialogue {
            margin: 15px 0;
            padding: 15px 20px;
            background-color: #f8f9fa;
            border-left: 4px solid #3498db;
            border-radius: 0 8px 8px 0;
            font-style: italic;
        }
        
        .dialogue-speaker {
            color: #3498db;
            font-weight: bold;
            margin-bottom: 5px;
        }
        
        .mark {
            color: #e74c3c;
            font-weight: bold;
        }
        
        /* 选择区域 */
        .choices-container {
            display: grid;
            grid-template-columns: 1fr;
            gap: 15px;
        }
        
        .choice-btn {
            background-color: #f8f9fa;
            border: 2px solid #e9ecef;
            border-radius: 10px;
            padding: 18px 20px 18px 50px;
            color: #495057;
            font-size: 1.1rem;
            text-align: left;
            cursor: pointer;
            transition: all 0.3s ease;
            position: relative;
            font-weight: 500;
        }
        
        .choice-btn:hover {
            background-color: #e9ecef;
            border-color: #adb5bd;
            transform: translateY(-3px);
            box-shadow: 0 5px 10px rgba(0, 0, 0, 0.08);
        }
        
        .choice-btn:active {
            transform: translateY(0);
        }
        
        .choice-btn::before {
            content: "";
            position: absolute;
            left: 20px;
            top: 50%;
            transform: translateY(-50%);
            width: 20px;
            height: 20px;
            border-radius: 50%;
            background-color: #8e44ad;
            color: white;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 0.9rem;
            font-weight: bold;
        }
        
        .choice-btn:nth-child(1)::before {
            content: "A";
        }
        
        .choice-btn:nth-child(2)::before {
            content: "B";
        }
        
        .choice-btn:nth-child(3)::before {
            content: "C";
        }
        
        .choice-btn:nth-child(4)::before {
            content: "D";
        }
        
        /* 侧边栏 */
        .game-sidebar {
            display: flex;
            flex-direction: column;
        }
        
        /* 命运节点列表 */
        .fate-container {
            background-color: white;
            border-radius: 12px;
            padding: 25px;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
            margin-bottom: 25px;
        }
        
        .sidebar-title {
            font-size: 1.4rem;
            color: #2c3e50;
            margin-bottom: 20px;
            font-weight: 600;
            display: flex;
            align-items: center;
        }
        
        .sidebar-title::before {
            content: "";
            width: 6px;
            height: 24px;
            background-color: #8e44ad;
            margin-right: 10px;
            border-radius: 3px;
        }
        
        .fate-list {
            list-style-type: none;
        }
        
        .fate-item {
            padding: 15px;
            margin-bottom: 12px;
            background-color: #f8f9fa;
            border-radius: 8px;
            border-left: 4px solid #dee2e6;
            cursor: pointer;
            transition: all 0.3s ease;
            display: flex;
            align-items: center;
        }
        
        .fate-item:hover {
            background-color: #e9ecef;
            transform: translateX(5px);
        }
        
        .fate-item.active {
            background-color: #f3e6f8;
            border-left-color: #8e44ad;
            font-weight: 600;
        }
        
        .fate-item.completed {
            background-color: #e8f5e9;
            border-left-color: #2ecc71;
            opacity: 0.8;
        }
        
        .fate-item.failed {
            background-color: #ffebee;
            border-left-color: #e74c3c;
            opacity: 0.8;
        }
        
        .fate-number {
            display: flex;
            align-items: center;
            justify-content: center;
            width: 30px;
            height: 30px;
            background-color: #6c757d;
            color: white;
            border-radius: 50%;
            margin-right: 15px;
            font-weight: 600;
            font-size: 0.9rem;
        }
        
        .fate-item.active .fate-number {
            background-color: #8e44ad;
        }
        
        .fate-item.completed .fate-number {
            background-color: #2ecc71;
        }
        
        .fate-item.failed .fate-number {
            background-color: #e74c3c;
        }
        
        /* 控制面板 */
        .control-container {
            background-color: white;
            border-radius: 12px;
            padding: 25px;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
        }
        
        .control-buttons {
            display: flex;
            flex-direction: column;
            gap: 15px;
        }
        
        .control-btn {
            padding: 16px;
            border-radius: 10px;
            font-size: 1.1rem;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
            border: none;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
        }
        
        .control-btn.restart {
            background-color: #f8f9fa;
            color: #495057;
            border: 2px solid #e9ecef;
        }
        
        .control-btn.restart:hover {
            background-color: #e9ecef;
            transform: translateY(-3px);
            box-shadow: 0 5px 10px rgba(0, 0, 0, 0.08);
        }
        
        .control-btn.endings {
            background: linear-gradient(135deg, #8e44ad, #9b59b6);
            color: white;
        }
        
        .control-btn.endings:hover {
            background: linear-gradient(135deg, #9b59b6, #8e44ad);
            transform: translateY(-3px);
            box-shadow: 0 5px 10px rgba(142, 68, 173, 0.3);
        }
        
        /* 结局显示 */
        .ending-container {
            background-color: white;
            border-radius: 12px;
            padding: 35px;
            box-shadow: 0 8px 25px rgba(0, 0, 0, 0.1);
            margin: 25px 0;
            text-align: center;
            border-top: 5px solid #e74c3c;
            animation: fadeIn 0.5s ease;
        }
        
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }
        
        .ending-title {
            font-size: 1.8rem;
            color: #e74c3c;
            margin-bottom: 20px;
            font-weight: 700;
        }
        
        .ending-text {
            font-size: 1.3rem;
            line-height: 1.8;
            color: #495057;
            margin-bottom: 30px;
        }
        
        .ending-message {
            background-color: #f8f9fa;
            border-radius: 10px;
            padding: 20px;
            margin-top: 25px;
            border-left: 4px solid #8e44ad;
        }
        
        .ending-message p {
            font-size: 1.1rem;
            color: #495057;
            margin-bottom: 10px;
        }
        
        .ending-message p:last-child {
            margin-bottom: 0;
            color: #e74c3c;
            font-weight: 600;
        }
        
        /* 游戏结束画面 */
        .game-over-container {
            background-color: white;
            border-radius: 12px;
            padding: 50px 40px;
            box-shadow: 0 8px 25px rgba(0, 0, 0, 0.1);
            margin: 30px 0;
            text-align: center;
            border-top: 5px solid #8e44ad;
        }
        
        .game-over-title {
            font-size: 2.2rem;
            color: #2c3e50;
            margin-bottom: 20px;
            font-weight: 700;
        }
        
        .game-over-stats {
            display: flex;
            justify-content: center;
            gap: 30px;
            margin: 30px 0;
            flex-wrap: wrap;
        }
        
        .game-over-stat {
            background-color: #f8f9fa;
            padding: 20px;
            border-radius: 10px;
            min-width: 150px;
        }
        
        .game-over-stat-value {
            font-size: 2.5rem;
            font-weight: 700;
            color: #8e44ad;
            margin-bottom: 5px;
        }
        
        .game-over-stat-label {
            font-size: 1rem;
            color: #7f8c8d;
            text-transform: uppercase;
            letter-spacing: 0.5px;
        }
        
        /* 提示框 */
        .hint-box {
            background-color: #f3e6f8;
            border-radius: 10px;
            padding: 18px;
            margin: 20px 0;
            border-left: 4px solid #8e44ad;
            display: flex;
            align-items: center;
        }
        
        .hint-icon {
            margin-right: 15px;
            font-size: 1.5rem;
            color: #8e44ad;
        }
        
        .hint-text {
            font-size: 1rem;
            color: #2c3e50;
            flex-grow: 1;
        }
        
        /* 底部信息 */
        .game-footer {
            text-align: center;
            padding: 20px;
            color: #7f8c8d;
            font-size: 0.9rem;
            margin-top: 20px;
            border-top: 1px solid #ecf0f1;
        }
        
        /* 响应式调整 */
        @media (max-width: 768px) {
            .game-title {
                font-size: 2rem;
            }
            
            .scene-container {
                padding: 20px;
            }
            
            .scene-text {
                font-size: 1.1rem;
            }
            
            .choice-btn {
                padding: 16px 20px 16px 50px;
                font-size: 1rem;
            }
            
            .game-info-bar {
                padding: 15px;
            }
            
            .info-item {
                min-width: calc(50% - 15px);
            }
        }
        
        @media (max-width: 480px) {
            .game-container {
                padding: 15px;
            }
            
            .game-header {
                padding: 20px;
            }
            
            .game-title {
                font-size: 1.8rem;
            }
            
            .info-item {
                min-width: 100%;
            }
            
            .scene-text::first-letter {
                font-size: 1.8rem;
            }
        }
    </style>
</head>
<body>
    <div class="game-container">
        <!-- 游戏头部 -->
        <div class="game-header">
            <h1 class="game-title">祥林嫂命运推演器</h1>
            <div class="game-subtitle">闯关游戏 - 体验祥林嫂的悲剧命运</div>
            <div class="game-author">淮南二中 周欣然</div>
        </div>
        
        <!-- 游戏信息栏 -->
        <div class="game-info-bar">
            <div class="info-item">
                <div class="info-icon fate-icon">⏳</div>
                <div class="info-label">命运节点</div>
                <div class="info-value" id="fate-node">开场</div>
            </div>
            <div class="info-item">
                <div class="info-icon attempts-icon">🔄</div>
                <div class="info-label">选择次数</div>
                <div class="info-value" id="attempts">0</div>
            </div>
            <div class="info-item">
                <div class="info-icon chapter-icon">📖</div>
                <div class="info-label">当前章节</div>
                <div class="info-value" id="chapter">开场界面</div>
            </div>
            <div class="info-item">
                <div class="info-icon progress-icon">📊</div>
                <div class="info-label">完成进度</div>
                <div class="info-value" id="progress">0/6</div>
            </div>
        </div>
        
        <!-- 游戏主体 -->
        <div class="game-main">
            <!-- 场景区域 -->
            <div class="scene-container" id="scene-container">
                <!-- 场景内容将通过JavaScript动态加载 -->
            </div>
            
            <!-- 侧边栏 -->
            <div class="game-sidebar">
                <!-- 命运节点列表 -->
                <div class="fate-container">
                    <h3 class="sidebar-title">命运节点</h3>
                    <ul class="fate-list" id="fate-list">
                        <li class="fate-item" id="fate1-item" data-fate="opening">
                            <div class="fate-number">1</div>
                            <div class="fate-text">开场界面</div>
                        </li>
                        <li class="fate-item" id="fate2-item" data-fate="first-act">
                            <div class="fate-number">2</div>
                            <div class="fate-text">第一幕：初丧</div>
                        </li>
                        <li class="fate-item" id="fate3-item" data-fate="second-act">
                            <div class="fate-number">3</div>
                            <div class="fate-text">第二幕：再嫁</div>
                        </li>
                        <li class="fate-item" id="fate4-item" data-fate="third-act">
                            <div class="fate-number">4</div>
                            <div class="fate-text">第三幕：丧子</div>
                        </li>
                        <li class="fate-item" id="fate5-item" data-fate="fourth-act">
                            <div class="fate-number">5</div>
                            <div class="fate-text">第四幕：回归</div>
                        </li>
                        <li class="fate-item" id="fate6-item" data-fate="final-act">
                            <div class="fate-number">6</div>
                            <div class="fate-text">最终节点</div>
                        </li>
                    </ul>
                </div>
                
                <!-- 控制面板 -->
                <div class="control-container">
                    <h3 class="sidebar-title">游戏控制</h3>
                    <div class="control-buttons">
                        <button class="control-btn restart" id="restart-game">
                            <span>🔄</span> 重新开始
                        </button>
                        <button class="control-btn endings" id="view-all-endings">
                            <span>📖</span> 查看所有结局
                        </button>
                    </div>
                </div>
                
                <!-- 提示框 -->
                <div class="hint-box">
                    <div class="hint-icon">💡</div>
                    <div class="hint-text">
                        提示：探索祥林嫂的不同命运路径，体验封建礼教下女性的悲剧命运。
                    </div>
                </div>
            </div>
        </div>
        
        <!-- 游戏底部信息 -->
        <div class="game-footer">
            本游戏基于鲁迅小说《祝福》改编，旨在体验旧社会女性在封建礼教压迫下的悲惨命运
        </div>
    </div>
    
    <!-- 背景音乐 -->
    <audio id="background-music" loop>
        <source src="https://assets.mixkit.co/music/preview/mixkit-melancholic-ambient-1085.mp3" type="audio/mpeg">
        您的浏览器不支持音频元素。
    </audio>
    
    <!-- 音效 -->
    <audio id="click-sound">
        <source src="https://assets.mixkit.co/sfx/preview/mixkit-select-click-1109.mp3" type="audio/mpeg">
    </audio>
    
    <script>
        // 游戏数据 - 根据祥林嫂命运推演器剧本
        const gameData = {
            opening: {
                id: "opening",
                chapter: "开场界面",
                text: `<strong>背景描述：</strong>旧历的年底毕竟最像年底，村镇上不必说，就在天空中也显出将到新年的气象来。灰白色的沉重的晚云中间时时发出闪光，接着一声钝响，是送灶的爆竹......天色愈阴暗了，下午竟下起雪来，雪花大的有梅花那么大，满天飞舞，夹着烟霭和忙碌的气色，将鲁镇乱成一团糟。<br><br>
                <strong>开场文字：</strong>你醒来，发现自己成了祥林嫂。<br><br>
                <em>她不是鲁镇人。有一年的冬初，四叔家里要换女工，做中人的卫老婆子带她进来了......头上扎着白头绳，乌裙，蓝夹袄，月白背心，年纪大约二十六七，脸色青黄，但两颊却还是红的。</em><br><br>
                丈夫祥林早逝，婆婆严苛。你手脚壮大，整日做活，似乎无穷的力气。<br><br>
                然而，命运的网已悄然收紧------`,
                choices: [
                    { text: "进入第一幕：初丧", next: "first-act", fate: "first-act" }
                ]
            },
            "first-act": {
                id: "first-act",
                chapter: "第一幕：初丧",
                text: `<strong>节点1：丈夫祥林病逝后，你该何去何从？</strong><br><br>
                丈夫祥林病逝数月，你渐感家中气氛有异。<br><br>
                一日黄昏，你做完饭，正欲回房，忽闻婆婆房中传来压低的说话声。你停步细听------<br><br>
                <div class="dialogue">
                    <div class="dialogue-speaker">婆婆（低声）：</div>
                    "......总是个拖累。再说，祥林走了，她还年轻，能守到几时？"
                </div>
                <div class="dialogue">
                    <div class="dialogue-speaker">XX（低声）：</div>
                    "老嫂子，你的难处我晓得。祥林走了，有些事......该打算得打算。"
                </div>
                <div class="dialogue">
                    <div class="dialogue-speaker">婆婆（压低声音）：</div>
                    "她倒是肯做活，手脚也勤快，只是终究......"
                </div><br>
                <strong>话音突然更低，你听不真切了，只觉心跳如鼓，一股寒意从脊背升起。</strong>`,
                choices: [
                    { text: "选项A：连夜逃走，自寻生路", next: "escape", outcome: "fail" },
                    { text: "选项B：隐忍不言，加倍勤苦", next: "endure", outcome: "fail" }
                ]
            },
            escape: {
                id: "escape",
                chapter: "第一幕：初丧",
                text: `<strong>剧情推演：</strong>你趁夜出逃，一路奔波，找到颇有做中人的卫婆子，请求她帮忙荐你一份谋生的出路。卫老婆子带你去了鲁镇，来到了一家念书人的大户人家里做工。<br><br>
                <em>你手脚都壮大，又只是顺着眼，不开一句口，很像一个安分耐劳的人。</em><br><br>
                你在鲁四老爷家安定下来："食物不论，力气是不惜的......实在比勤快的男人还勤快。"<br><br>
                然而半年后，卫家人寻踪而至......<br><br>
                <span class="mark">➔强制转向：婆婆带人将你强行绑回，以八十千钱卖入贺家坳。</span>`,
                choices: [
                    { text: "继续命运之路", next: "second-act", fate: "second-act" }
                ]
            },
            endure: {
                id: "endure",
                chapter: "第一幕：初丧",
                text: `<strong>剧情推演：</strong>你不敢多问，只得更加埋头苦做，天不亮便起，夜深才歇，想把那份不安用劳作压下去。<br><br>
                婆婆待你依旧不冷不热，只是偶尔看你时，眼神复杂。<br><br>
                某日，婆婆称要带你去邻村走亲戚，让你换上那件新做的衣裳。外头逐渐传来唢呐、喇叭和鞭炮声。<br><br>
                <div class="dialogue">
                    <div class="dialogue-speaker">婆婆：</div>
                    "祥林嫂，莫怪娘心狠。你去贺家好生过日子罢。"
                </div><br>
                这时你才知道，原来婆婆已为你做好了安排。<br><br>
                你浑身冰凉，瞬间明白了所有。`,
                choices: [
                    { text: "继续命运之路", next: "second-act", fate: "second-act" }
                ]
            },
            "second-act": {
                id: "second-act",
                chapter: "第二幕：再嫁",
                text: `<strong>节点2：被迫嫁与贺老六，你将如何面对这段婚姻？</strong><br><br>
                你婆婆是个精明强干的女人，很有打算，所以就将你嫁到山里去。因为倘许给本村人，财礼就不多；唯独肯嫁进深山野坳里去的女人少，所以她就到手了八十千。现在第二个儿子的媳妇也娶进了，财礼花了五十，除去办喜事的费用，还剩十多千。<br><br>
                可是你该怎么办呢？`,
                choices: [
                    { text: "选项A：激烈反抗，誓死不从", next: "resist", outcome: "fail" },
                    { text: "选项B：认命接受，尝试过日子", next: "accept", outcome: "fail" }
                ]
            },
            resist: {
                id: "resist",
                chapter: "第二幕：再嫁",
                text: `<strong>剧情推演：</strong>你一头撞在香案角上，头上碰了一个大窟窿，鲜血直流，用了两把香灰，包上两块红布还止不住血呢。众人拥上来，直到七手八脚的将你和陌生男人反关在新房里。<br><br>
                参加你婚礼的人们议论着："听说第二天也没有起来。"<br><br>
                而你，到年底就生了一个男孩子。<br><br>
                然而"天有不测风云"，贺老六突患伤寒，一病不起。为治病耗尽家财，最终撒手人寰。`,
                choices: [
                    { text: "继续命运之路", next: "third-act", fate: "third-act" }
                ]
            },
            accept: {
                id: "accept",
                chapter: "第二幕：再嫁",
                text: `<strong>剧情推演：</strong>你呆呆望着这一切，泪水模糊了眼眶。心中泛起一阵阵的苦涩，抗拒、惊诧、恍惚、让你不知所措。接亲的人来了。屋里屋外忽然闹哄哄的，几个陌生妇人围上来，给你套上一件半新的红袄。你像木偶般任人摆布，只觉得手脚冰凉，耳边嗡嗡作响。有人在笑，有人在催促，有人在说你"有福气"。<br><br>
                有人按住你的肩，把你塞进了轿子。<br><br>
                当停在深山处的贺家门前时，你似乎才反应过来。<br><br>
                日子就这样开始了。<br><br>
                贺老六是个闷头干活的人，话很少，对你也不冷不热。直到第二年春天，你生下了阿毛。<br><br>
                然而"天有不测风云"，贺老六突患伤寒，一病不起。为治病耗尽家财，最终撒手人寰。`,
                choices: [
                    { text: "继续命运之路", next: "third-act", fate: "third-act" }
                ]
            },
            "third-act": {
                id: "third-act",
                chapter: "第三幕：丧子",
                text: `<strong>贺老六下葬了，从那天起，你们母子开始了相依为命的日子。</strong><br><br>
                你去后山采野菜，想着晚上可以拌点豆子一起煮。回来时，看见门槛边的豆子撒了一地。<br><br>
                你发疯似的找，喊得喉咙出血。最后在山坳边，找到了那只小小的、沾满泥土和血迹的鞋。<br><br>
                <div class="dialogue">
                    <div class="dialogue-speaker">邻人说：</div>
                    "怕是遭了狼了......"
                </div><br>
                <strong>那一刻，你的世界塌了。</strong><br><br>
                你抱着那只小鞋，在门槛上坐了三天三夜。不哭，不闹，只是坐着。`,
                choices: [
                    { text: "选项A：留在贺家，守着回忆生活", next: "stay", outcome: "fail" },
                    { text: "选项B：独自离开，去外地谋生", next: "leave", outcome: "fail" }
                ]
            },
            stay: {
                id: "stay",
                chapter: "第三幕：丧子",
                text: `<strong>剧情推演：</strong>你舍不得走。屋里处处是阿毛的影子。你整日坐在门槛上，喃喃重复："我真傻，真的......"<br><br>
                不久，大伯来了，冷着脸说："这屋要收回了。你克死丈夫又克死儿子，贺家留不得你。"<br><br>
                你被赶出家门，抱着包袱茫然四顾。<br><br>
                <strong>天地之大，竟无一处可容你。</strong><br><br>
                你忽然想起鲁镇------那个你曾踏实做过工、吃过安稳饭的地方。<br><br>
                尽管记得四婶挑剔的眼神，但饥饿和寒冷逼着你迈开脚步。<br><br>
                你朝着鲁镇的方向走去，心中只剩一个念头：<br><br>
                <strong>"至少......那里或许还能给我一口饭吃。"</strong>`,
                choices: [
                    { text: "继续命运之路", next: "fourth-act", fate: "fourth-act" }
                ]
            },
            leave: {
                id: "leave",
                chapter: "第三幕：丧子",
                text: `<strong>剧情推演：</strong>这屋子你一刻也待不下去了。每一处都刺痛你。<br><br>
                你收拾了仅有的几件衣服，带着阿毛那只小鞋离开了贺家坳。<br><br>
                回到了那个曾经做工的鲁镇`,
                choices: [
                    { text: "继续命运之路", next: "fourth-act", fate: "fourth-act" }
                ]
            },
            "fourth-act": {
                id: "fourth-act",
                chapter: "第四幕：回归",
                text: `<strong>节点4：重回鲁四老爷家，众人视你为"不祥之人"。柳妈建议你捐门槛赎罪。</strong><br><br>
                你重回鲁镇，鲁四老爷勉强收留，但立下规矩：不得参与祭祀。<br><br>
                众人视你为"克夫克子"的不祥之人，避之不及。<br><br>
                原本由你操持的祝福仪式，现在也不让你参加了。只打发你烧火。<br><br>
                <div class="dialogue">
                    <div class="dialogue-speaker">信佛的柳妈对你说：</div>
                    "你嫁了两次，到了阴司，阎王要把你锯成两半，分给两个男人。"<br>
                    "只有捐一条门槛，让千人踏、万人跨，才能赎罪。"<br>
                    "要十二千钱------你两年的工钱。"
                </div>`,
                choices: [
                    { text: "选项A：倾尽所有，捐门槛", next: "donate", outcome: "fail" },
                    { text: "选项B：拒绝迷信，不捐门槛", next: "refuse", outcome: "fail" }
                ]
            },
            donate: {
                id: "donate",
                chapter: "第四幕：回归",
                text: `<strong>剧情推演：</strong>你开始拼命攒钱，吃最差、穿最破，两年后终于攒够。<br><br>
                你去土地庙捐了门槛，看着它被安在庙门前。<br><br>
                你觉得自己赎清了罪，终于能抬头做人了。<br><br>
                冬至祭祖，你坦然伸手去摆祭品------<br><br>
                <div class="dialogue">
                    <div class="dialogue-speaker">四婶厉声喝止，夺过你手中的筷子：</div>
                    "祥林嫂！你放着罢！"<br>
                    "你捐一百条也没用！再嫁过的女人，永远不干净！"
                </div><br>
                你僵在原地，看着那条被千人踏的门槛。<br><br>
                原来，罪是赎不掉的。`,
                choices: [
                    { text: "继续命运之路", next: "fifth-act", fate: "fifth-act" }
                ]
            },
            refuse: {
                id: "refuse",
                chapter: "第四幕：回归",
                text: `<strong>剧情推演：</strong>你摇头："我......没罪。"<br><br>
                柳妈摇头走开，说你"不知悔改"。<br><br>
                你在鲁家的处境更糟，被视为"心不诚的罪人"。<br><br>
                年前，鲁四老爷将你辞退：<br><br>
                <div class="dialogue">
                    <div class="dialogue-speaker">鲁四老爷：</div>
                    "家里用不了这么多人了。"
                </div><br>
                你流落街头，成为乞丐。<br><br>
                雪夜，你蜷缩在墙角，无人问津。`,
                choices: [
                    { text: "查看结局", next: "ending-abandoned" }
                ]
            },
            "fifth-act": {
                id: "fifth-act",
                chapter: "第五幕：彻底崩溃",
                text: `<strong>节点5：四婶不许你碰祭品，你意识到捐门槛无用。</strong>`,
                choices: [
                    { text: "选项A：上前质问，讨要公道", next: "confront", outcome: "fail" },
                    { text: "选项B：默默退下，彻底认命", next: "submit", outcome: "fail" }
                ]
            },
            confront: {
                id: "confront",
                chapter: "第五幕：彻底崩溃",
                text: `<strong>剧情推演：</strong>你颤抖着上前，第一次直视四婶："我......我捐了门槛了......为什么还不能碰？"<br><br>
                四婶像被火烫到：<em>"你捐一百条也没用！再嫁过的女人，就是不干净！"</em><br><br>
                <span class="mark">➔触发事件：当夜，你被逐出鲁家。</span>`,
                choices: [
                    { text: "继续命运之路", next: "final-act", fate: "final-act" }
                ]
            },
            submit: {
                id: "submit",
                chapter: "第五幕：彻底崩溃",
                text: `<strong>剧情推演：</strong>你像被抽去筋骨，默默退到厨房。从此你眼神空洞，反复自言自语：<em>"我捐了门槛的......我捐了的......"</em><br><br>
                <em>这一回你的变化非常大，第二天，不但眼睛窈陷下去，连精神也更不济了。而且很胆怯，不独怕暗夜，怕黑影，即使看见人，虽是自己的主人，也总惴惴的，有如在白天出穴游行的小鼠，否则呆坐着，直是一个木偶人。不半年，头发也花白起来了，记性尤其坏，甚而至于常常忘却了去掏米。</em><br><br>
                随后鲁家嫌你"痴傻"，将你赶了出去。`,
                choices: [
                    { text: "继续命运之路", next: "final-act", fate: "final-act" }
                ]
            },
            "final-act": {
                id: "final-act",
                chapter: "最终节点X：祝福之夜·与\"我\"的对话",
                text: `<strong>背景：</strong>被逐出后，你流落街头。今日是"祝福"大典：<br><br>
                <em>"爆竹声联绵不断，似乎合成一天音响的浓云，夹着团团飞舞的雪花，拥抱了全市镇。"</em><br><br>
                你遇见了一个"出过门""见识多"的读书人。<br><br>
                <div class="dialogue">
                    <div class="dialogue-speaker">读书人：</div>
                    "你回来了？"
                </div>
                <div class="dialogue">
                    <div class="dialogue-speaker">你：</div>
                    "是的。"
                </div>
                <div class="dialogue">
                    <div class="dialogue-speaker">你：</div>
                    "这正好。你是识字的，又是出门人，见识得多。我正要问你一件事------"
                </div><br>
                <strong>最后选择：你将问出哪个问题？</strong>`,
                choices: [
                    { text: "选项A：问魂灵有无：\"一个人死了之后，究竟有没有魂灵的？\"", next: "soul-question", outcome: "fail" },
                    { text: "选项B：问命运公道：\"这世上，可有公道么？\"", next: "justice-question", outcome: "fail" }
                ]
            },
            "soul-question": {
                id: "soul-question",
                chapter: "最终结局",
                ending: "〖神前冻骨〗",
                text: `<strong>剧情推演：</strong>你紧紧盯着他，问出这个困扰你至深的问题。他支吾着：<em>"也许有罢，------我想。"</em><br><br>
                你不满足，追问：<em>"那么，也就有地狱了？"</em><br><br>
                他含糊答道：<em>"论理，就该也有。------然而也未必，......"</em><br><br>
                你最后的希望破灭，喃喃道：<em>"那么，死掉的一家的人，都能见面的？"</em>`,
                final: true,
                choices: [
                    { text: "查看结局", next: "ending-frozen" }
                ]
            },
            "justice-question": {
                id: "justice-question",
                chapter: "最终结局",
                ending: "〖雪地孤魂〗",
                text: `<strong>剧情推演：</strong>他愣住了，这个直白的问题让他难以回答。他只能嗫嚅：<em>"这......你且安心......"</em><br><br>
                你苦笑：<em>"我捐了门槛，千人踏，万人跨，为何还是罪人？"</em><br><br>
                他无言以对。你转身，消失在雪夜中。`,
                final: true,
                choices: [
                    { text: "查看结局", next: "ending-snow" }
                ]
            },
            "ending-frozen": {
                id: "ending-frozen",
                chapter: "结局：〖神前冻骨〗",
                text: `<em>"看见豆一般大的黄色的灯火光，接着又听得毕毕剥剥的鞭炮，是鲁老爷家正在'祝福'了......"</em><br><br>
                <em>"只觉得天地圣众歆享了牲醴和香烟，都醉醺醺的在空中蹒跚，预备给鲁镇的人们以无限的幸福。"</em><br><br>
                而你，踉跄离开，在土地庙前冻僵。`,
                ending: true,
                choices: [
                    { text: "重新开始命运推演", next: "opening" },
                    { text: "查看所有结局", next: "all_endings" }
                ]
            },
            "ending-snow": {
                id: "ending-snow",
                chapter: "结局：〖雪地孤魂〗",
                text: `<em>"看见豆一般大的黄色的灯火光，接着又听得毕毕剥剥的鞭炮，是鲁老爷家正在'祝福'了......"</em><br><br>
                <em>"只觉得天地圣众歆享了牲醴和香烟，都醉醺醺的在空中蹒跚，预备给鲁镇的人们以无限的幸福。"</em><br><br>
                而你，倒在雪地中。`,
                ending: true,
                choices: [
                    { text: "重新开始命运推演", next: "opening" },
                    { text: "查看所有结局", next: "all_endings" }
                ]
            },
            "ending-abandoned": {
                id: "ending-abandoned",
                chapter: "结局：〖风雪弃骸〗",
                text: `雪夜，你蜷缩在墙角，无人问津。<br><br>
                <em>"看见豆一般大的黄色的灯火光，接着又听得毕毕剥剥的鞭炮，是鲁老爷家正在'祝福'了......"</em><br><br>
                <em>"只觉得天地圣众歆享了牲醴和香烟，都醉醺醺的在空中蹒跚，预备给鲁镇的人们以无限的幸福。"</em><br><br>
                而你，无声无息地消失在风雪中。`,
                ending: true,
                choices: [
                    { text: "重新开始命运推演", next: "opening" },
                    { text: "查看所有结局", next: "all_endings" }
                ]
            }
        };

        // 游戏状态
        let currentScene = "opening";
        let attempts = 0;
        let completedFates = [];
        let currentFate = "opening";
        let gameEnded = false;

        // DOM元素
        const sceneContainer = document.getElementById("scene-container");
        const fateNodeElement = document.getElementById("fate-node");
        const attemptsElement = document.getElementById("attempts");
        const chapterElement = document.getElementById("chapter");
        const progressElement = document.getElementById("progress");
        const fateList = document.getElementById("fate-list");
        const restartGameBtn = document.getElementById("restart-game");
        const viewAllEndingsBtn = document.getElementById("view-all-endings");
        const backgroundMusic = document.getElementById("background-music");
        const clickSound = document.getElementById("click-sound");

        // 初始化游戏
        function initGame() {
            updateScene();
            updateStats();
            setupEventListeners();
            
            // 设置背景音乐
            backgroundMusic.volume = 0.08;
            backgroundMusic.play().catch(e => {
                console.log("音乐自动播放被阻止，需要用户交互");
            });
            
            // 设置点击音效
            clickSound.volume = 0.1;
        }

        // 更新场景
        function updateScene() {
            const scene = gameData[currentScene];
            
            // 更新场景内容
            if (scene.ending) {
                // 结局场景
                sceneContainer.innerHTML = `
                    <div class="scene-header">
                        <h2 class="scene-title">命运结局</h2>
                        <div class="scene-chapter">${scene.chapter}</div>
                    </div>
                    <div class="scene-content">
                        <div class="ending-container">
                            <div class="ending-title">${scene.chapter}</div>
                            <div class="ending-text">${scene.text}</div>
                            <div class="ending-message">
                                <p>你已经进行了 ${attempts} 次命运选择，体验了 ${completedFates.length} 个不同的命运节点。</p>
                                <p>这就是祥林嫂的命运——在封建礼教的压迫下，女性的反抗与挣扎最终都归于悲剧。</p>
                            </div>
                        </div>
                    </div>
                    <div class="choices-container">
                        ${scene.choices.map((choice, index) => `
                            <button class="choice-btn" data-next="${choice.next}">${choice.text}</button>
                        `).join('')}
                    </div>
                `;
                
                // 标记当前命运节点为已完成
                if (currentFate && !completedFates.includes(currentFate)) {
                    completedFates.push(currentFate);
                }
                markFateAsCompleted(currentFate, "completed");
            } else {
                // 普通场景
                sceneContainer.innerHTML = `
                    <div class="scene-header">
                        <h2 class="scene-title">${scene.chapter}</h2>
                        <div class="scene-chapter">${getFateStage(currentScene)}</div>
                    </div>
                    <div class="scene-content">
                        <div class="scene-text">${scene.text}</div>
                    </div>
                    <div class="choices-container">
                        ${scene.choices.map((choice, index) => `
                            <button class="choice-btn" data-next="${choice.next}" data-fate="${choice.fate || ''}" data-outcome="${choice.outcome || ''}">${choice.text}</button>
                        `).join('')}
                    </div>
                `;
                
                // 如果是命运节点场景，更新当前命运节点
                if (scene.chapter.includes("第一幕") || scene.chapter.includes("第二幕") || 
                    scene.chapter.includes("第三幕") || scene.chapter.includes("第四幕") || 
                    scene.chapter.includes("第五幕") || scene.chapter.includes("最终节点")) {
                    currentFate = scene.id;
                    markFateAsActive(currentFate);
                }
            }
            
            // 添加选择按钮事件监听
            const choiceButtons = sceneContainer.querySelectorAll(".choice-btn");
            choiceButtons.forEach(button => {
                button.addEventListener("click", () => {
                    playClickSound();
                    const nextScene = button.getAttribute("data-next");
                    const fate = button.getAttribute("data-fate");
                    const outcome = button.getAttribute("data-outcome");
                    
                    // 记录尝试次数
                    if (outcome === "fail") {
                        attempts++;
                    }
                    
                    // 如果选择的是命运节点，标记为尝试过
                    if (fate) {
                        if (!completedFates.includes(fate)) {
                            completedFates.push(fate);
                        }
                        markFateAsAttempted(fate);
                    }
                    
                    // 更新场景
                    currentScene = nextScene;
                    
                    // 检查是否是最终场景
                    if (nextScene === "all_endings") {
                        showAllEndings();
                    } else {
                        updateScene();
                        updateStats();
                    }
                });
            });
            
            // 更新关卡显示
            updateChapterDisplay();
        }

        // 获取命运阶段
        function getFateStage(sceneId) {
            if (sceneId === "opening") return "开场";
            if (sceneId.includes("first-act") || sceneId === "escape" || sceneId === "endure") return "第一幕";
            if (sceneId.includes("second-act") || sceneId === "resist" || sceneId === "accept") return "第二幕";
            if (sceneId.includes("third-act") || sceneId === "stay" || sceneId === "leave") return "第三幕";
            if (sceneId.includes("fourth-act") || sceneId === "donate" || sceneId === "refuse") return "第四幕";
            if (sceneId.includes("fifth-act") || sceneId === "confront" || sceneId === "submit") return "第五幕";
            if (sceneId.includes("final-act") || sceneId === "soul-question" || sceneId === "justice-question") return "最终节点";
            if (sceneId.includes("ending")) return "结局";
            return "命运推演";
        }

        // 更新游戏状态
        function updateStats() {
            // 更新命运节点显示
            fateNodeElement.textContent = getFateStage(currentScene);
            
            // 更新尝试次数
            attemptsElement.textContent = attempts;
            
            // 更新已完成命运节点
            progressElement.textContent = `${completedFates.length}/6`;
            
            // 更新章节显示
            updateChapterDisplay();
        }

        // 更新章节显示
        function updateChapterDisplay() {
            const scene = gameData[currentScene];
            chapterElement.textContent = scene.chapter;
        }

        // 标记命运节点为活动状态
        function markFateAsActive(fateId) {
            const fateItems = document.querySelectorAll(".fate-item");
            fateItems.forEach(item => {
                item.classList.remove("active");
                if (item.id === `${fateId}-item`) {
                    item.classList.add("active");
                }
            });
        }

        // 标记命运节点为尝试过
        function markFateAsAttempted(fateId) {
            const fateItem = document.getElementById(`${fateId}-item`);
            if (fateItem && !fateItem.classList.contains("completed") && !fateItem.classList.contains("failed")) {
                fateItem.classList.add("attempted");
            }
        }

        // 标记命运节点为已完成
        function markFateAsCompleted(fateId, status) {
            // 根据命运ID找到对应的命运节点
            let fateItem = null;
            if (fateId === "opening" || fateId === "first-act" || fateId === "escape" || fateId === "endure") {
                fateItem = document.getElementById("fate1-item");
            } else if (fateId === "second-act" || fateId === "resist" || fateId === "accept") {
                fateItem = document.getElementById("fate2-item");
            } else if (fateId === "third-act" || fateId === "stay" || fateId === "leave") {
                fateItem = document.getElementById("fate3-item");
            } else if (fateId === "fourth-act" || fateId === "donate" || fateId === "refuse") {
                fateItem = document.getElementById("fate4-item");
            } else if (fateId === "fifth-act" || fateId === "confront" || fateId === "submit") {
                fateItem = document.getElementById("fate5-item");
            } else if (fateId === "final-act" || fateId === "soul-question" || fateId === "justice-question") {
                fateItem = document.getElementById("fate6-item");
            }
            
            if (fateItem) {
                fateItem.classList.remove("active", "attempted");
                fateItem.classList.add(status);
            }
        }

        // 播放点击音效
        function playClickSound() {
            clickSound.currentTime = 0;
            clickSound.play().catch(e => console.log("音效播放失败:", e));
        }

        // 显示游戏结束画面
        function showGameOver(message) {
            gameEnded = true;
            sceneContainer.innerHTML = `
                <div class="game-over-container">
                    <div class="game-over-title">命运推演结束</div>
                    <div class="ending-text">${message}</div>
                    <div class="game-over-stats">
                        <div class="game-over-stat">
                            <div class="game-over-stat-value">${attempts}</div>
                            <div class="game-over-stat-label">选择次数</div>
                        </div>
                        <div class="game-over-stat">
                            <div class="game-over-stat-value">${completedFates.length}</div>
                            <div class="game-over-stat-label">命运节点</div>
                        </div>
                        <div class="game-over-stat">
                            <div class="game-over-stat-value">${getEndingCount()}</div>
                            <div class="game-over-stat-label">达成结局</div>
                        </div>
                    </div>
                    <div class="ending-message">
                        <p>你已经体验了祥林嫂的不同命运路径，感受到了封建礼教下女性命运的无奈与悲哀。</p>
                        <p>这就是祥林嫂的悲剧——在封建社会的重重压迫下，女性的反抗与挣扎最终都归于无声的消逝。</p>
                    </div>
                    <button class="control-btn endings" id="restart-from-gameover" style="margin-top: 30px;">重新开始命运推演</button>
                </div>
            `;
            
            document.getElementById("restart-from-gameover").addEventListener("click", () => {
                playClickSound();
                restartGame();
            });
        }

        // 获取结局数量
        function getEndingCount() {
            const endings = ["ending-frozen", "ending-snow", "ending-abandoned"];
            let count = 0;
            endings.forEach(ending => {
                if (completedFates.includes(ending) || currentScene === ending) {
                    count++;
                }
            });
            return count;
        }

        // 显示所有结局
        function showAllEndings() {
            const allEndings = [
                {
                    title: "〖神前冻骨〗",
                    description: "祥林嫂在土地庙前冻僵而死，临死前追问灵魂与地狱的存在，希望与死去的家人团聚。"
                },
                {
                    title: "〖雪地孤魂〗",
                    description: "祥林嫂在雪夜中孤寂死去，临死前质问世间公道，控诉封建礼教的不公与虚伪。"
                },
                {
                    title: "〖风雪弃骸〗",
                    description: "祥林嫂拒绝捐门槛，被视为不祥之人，被逐出鲁家后冻饿而死，成为无人问津的弃骸。"
                }
            ];
            
            sceneContainer.innerHTML = `
                <div class="scene-header">
                    <h2 class="scene-title">所有命运结局</h2>
                    <div class="scene-chapter">结局汇总</div>
                </div>
                <div class="scene-content">
                    <div class="ending-container">
                        <div class="ending-title">所有命运结局</div>
                        <div class="ending-text">
                            <p>在《祝福》的世界里，祥林嫂无论选择哪条路，最终都走向悲剧。以下是可能的所有结局：</p>
                            <ul style="text-align: left; margin: 20px 0; padding-left: 20px; font-size: 1.1rem;">
                                ${allEndings.map(ending => `
                                    <li style="margin-bottom: 15px; color: #495057;">
                                        <strong style="color: #8e44ad;">${ending.title}</strong><br>
                                        ${ending.description}
                                    </li>
                                `).join('')}
                            </ul>
                            <p>这些结局反映了封建礼教下女性的悲惨命运：她们被剥夺了自主权，被物化、被买卖、被歧视，最终在社会的冷漠中无声消逝。</p>
                        </div>
                        <div class="control-buttons" style="margin-top: 25px;">
                            <button class="control-btn restart" id="back-to-game">返回游戏</button>
                            <button class="control-btn endings" id="restart-from-endings">重新开始游戏</button>
                        </div>
                    </div>
                </div>
            `;
            
            document.getElementById("back-to-game").addEventListener("click", () => {
                playClickSound();
                updateScene();
            });
            
            document.getElementById("restart-from-endings").addEventListener("click", () => {
                playClickSound();
                restartGame();
            });
        }

        // 重新开始游戏
        function restartGame() {
            currentScene = "opening";
            attempts = 0;
            completedFates = [];
            currentFate = "opening";
            gameEnded = false;
            
            // 重置命运节点状态
            const fateItems = document.querySelectorAll(".fate-item");
            fateItems.forEach(item => {
                item.classList.remove("active", "attempted", "completed", "failed");
            });
            
            updateScene();
            updateStats();
        }

        // 设置事件监听器
        function setupEventListeners() {
            // 重新开始游戏按钮
            restartGameBtn.addEventListener("click", () => {
                playClickSound();
                restartGame();
            });
            
            // 查看所有结局按钮
            viewAllEndingsBtn.addEventListener("click", () => {
                playClickSound();
                showAllEndings();
            });
            
            // 命运节点列表点击事件
            const fateItems = document.querySelectorAll(".fate-item");
            fateItems.forEach(item => {
                item.addEventListener("click", () => {
                    playClickSound();
                    const fateId = item.getAttribute("data-fate");
                    
                    // 跳转到对应的命运节点
                    if (fateId === "opening") {
                        currentScene = "opening";
                    } else if (fateId === "first-act") {
                        currentScene = "first-act";
                    } else if (fateId === "second-act") {
                        currentScene = "second-act";
                    } else if (fateId === "third-act") {
                        currentScene = "third-act";
                    } else if (fateId === "fourth-act") {
                        currentScene = "fourth-act";
                    } else if (fateId === "final-act") {
                        currentScene = "final-act";
                    }
                    
                    updateScene();
                    updateStats();
                });
            });
            
            // 添加键盘快捷键
            document.addEventListener("keydown", (e) => {
                // 数字键1-6选择命运节点
                if (e.key >= "1" && e.key <= "6") {
                    const fateIds = ["opening", "first-act", "second-act", "third-act", "fourth-act", "final-act"];
                    const fateId = fateIds[parseInt(e.key) - 1];
                    if (gameData[fateId]) {
                        playClickSound();
                        currentScene = fateId;
                        updateScene();
                        updateStats();
                    }
                }
                
                // R键重新开始
                if (e.key === "r" || e.key === "R") {
                    playClickSound();
                    restartGame();
                }
                
                // ESC键查看所有结局
                if (e.key === "Escape") {
                    playClickSound();
                    showAllEndings();
                }
            });
        }

        // 页面加载完成后初始化游戏
        document.addEventListener("DOMContentLoaded", initGame);
    </script>
</body>
</html>
