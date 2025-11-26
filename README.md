# Pet--dairy-
With your pet friends every day
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>我的宠物日记 - 在线版</title>
    <meta name="description" content="记录和分享您的宠物日常生活">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <style>
        :root {
            --primary-color: #7e57c2;
            --secondary-color: #ffcc80;
            --accent-color: #80deea;
            --light-color: #f5f5f5;
            --dark-color: #424242;
            --success-color: #66bb6a;
            --warning-color: #ffa726;
            --danger-color: #ef5350;
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background-color: #f0f2f5;
            color: var(--dark-color);
            line-height: 1.6;
        }
        
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px;
        }
        
        header {
            background: linear-gradient(135deg, var(--primary-color), var(--accent-color));
            color: white;
            padding: 20px 0;
            border-radius: 0 0 15px 15px;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
            margin-bottom: 30px;
        }
        
        .header-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .logo {
            display: flex;
            align-items: center;
            gap: 15px;
        }
        
        .logo i {
            font-size: 2.5rem;
        }
        
        .logo h1 {
            font-size: 1.8rem;
            font-weight: 600;
        }
        
        nav ul {
            display: flex;
            list-style: none;
            gap: 20px;
        }
        
        nav a {
            color: white;
            text-decoration: none;
            font-weight: 500;
            padding: 8px 15px;
            border-radius: 20px;
            transition: all 0.3s ease;
        }
        
        nav a:hover, nav a.active {
            background-color: rgba(255, 255, 255, 0.2);
        }
        
        .main-content {
            display: grid;
            grid-template-columns: 1fr 2fr;
            gap: 25px;
        }
        
        .card {
            background: white;
            border-radius: 15px;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.05);
            padding: 20px;
            margin-bottom: 25px;
        }
        
        .card-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 15px;
            padding-bottom: 10px;
            border-bottom: 1px solid #eee;
        }
        
        .card-title {
            font-size: 1.2rem;
            font-weight: 600;
            color: var(--primary-color);
        }
        
        .btn {
            background-color: var(--primary-color);
            color: white;
            border: none;
            padding: 8px 15px;
            border-radius: 20px;
            cursor: pointer;
            font-weight: 500;
            transition: all 0.3s ease;
            display: inline-flex;
            align-items: center;
            gap: 5px;
        }
        
        .btn:hover {
            background-color: #6a4bac;
            transform: translateY(-2px);
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
        }
        
        .btn-secondary {
            background-color: var(--secondary-color);
            color: var(--dark-color);
        }
        
        .btn-secondary:hover {
            background-color: #e6b566;
        }
        
        .pet-profile {
            text-align: center;
            padding: 20px;
        }
        
        .pet-avatar {
            width: 150px;
            height: 150px;
            border-radius: 50%;
            object-fit: cover;
            border: 5px solid var(--secondary-color);
            margin: 0 auto 15px;
        }
        
        .pet-name {
            font-size: 1.5rem;
            font-weight: 600;
            margin-bottom: 5px;
        }
        
        .pet-breed {
            color: #777;
            margin-bottom: 15px;
        }
        
        .pet-stats {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 15px;
            margin-top: 20px;
        }
        
        .stat {
            background: var(--light-color);
            padding: 10px;
            border-radius: 10px;
            text-align: center;
        }
        
        .stat-value {
            font-size: 1.5rem;
            font-weight: 600;
            color: var(--primary-color);
        }
        
        .stat-label {
            font-size: 0.85rem;
            color: #777;
        }
        
        .entry-form {
            margin-bottom: 25px;
        }
        
        .form-group {
            margin-bottom: 15px;
        }
        
        .form-group label {
            display: block;
            margin-bottom: 5px;
            font-weight: 500;
        }
        
        .form-control {
            width: 100%;
            padding: 10px 15px;
            border: 1px solid #ddd;
            border-radius: 10px;
            font-size: 1rem;
            transition: all 0.3s ease;
        }
        
        .form-control:focus {
            border-color: var(--primary-color);
            outline: none;
            box-shadow: 0 0 0 2px rgba(126, 87, 194, 0.2);
        }
        
        textarea.form-control {
            min-height: 100px;
            resize: vertical;
        }
        
        .mood-selector {
            display: flex;
            gap: 10px;
            margin-top: 5px;
        }
        
        .mood-option {
            flex: 1;
            text-align: center;
            padding: 10px;
            border: 2px solid #ddd;
            border-radius: 10px;
            cursor: pointer;
            transition: all 0.3s ease;
        }
        
        .mood-option:hover {
            border-color: var(--primary-color);
        }
        
        .mood-option.selected {
            border-color: var(--primary-color);
            background-color: rgba(126, 87, 194, 0.1);
        }
        
        .mood-option i {
            font-size: 1.5rem;
            margin-bottom: 5px;
        }
        
        .entries-list {
            max-height: 400px;
            overflow-y: auto;
        }
        
        .entry-item {
            padding: 15px;
            border-bottom: 1px solid #eee;
            display: flex;
            gap: 15px;
        }
        
        .entry-item:last-child {
            border-bottom: none;
        }
        
        .entry-date {
            font-size: 0.85rem;
            color: #777;
            margin-bottom: 5px;
        }
        
        .entry-mood {
            font-size: 1.5rem;
            margin-right: 10px;
        }
        
        .entry-content {
            flex: 1;
        }
        
        .entry-title {
            font-weight: 600;
            margin-bottom: 5px;
        }
        
        .entry-actions {
            display: flex;
            gap: 5px;
        }
        
        .entry-action {
            background: none;
            border: none;
            cursor: pointer;
            color: #777;
            font-size: 0.9rem;
            transition: color 0.3s;
        }
        
        .entry-action:hover {
            color: var(--primary-color);
        }
        
        .chart-container {
            height: 300px;
            margin-top: 15px;
        }
        
        .photos-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(120px, 1fr));
            gap: 10px;
            margin-top: 15px;
        }
        
        .photo-item {
            aspect-ratio: 1;
            border-radius: 10px;
            overflow: hidden;
            position: relative;
        }
        
        .photo-item img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.3s ease;
        }
        
        .photo-item:hover img {
            transform: scale(1.05);
        }
        
        .empty-state {
            text-align: center;
            padding: 40px 20px;
            color: #777;
        }
        
        .empty-state i {
            font-size: 3rem;
            margin-bottom: 15px;
            color: #ddd;
        }
        
        .data-management {
            margin-top: 20px;
            display: flex;
            gap: 10px;
            flex-wrap: wrap;
        }
        
        .notification {
            position: fixed;
            top: 20px;
            right: 20px;
            padding: 15px 20px;
            border-radius: 10px;
            color: white;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
            z-index: 1000;
            transform: translateX(150%);
            transition: transform 0.3s ease;
        }
        
        .notification.show {
            transform: translateX(0);
        }
        
        .notification.success {
            background-color: var(--success-color);
        }
        
        .notification.error {
            background-color: var(--danger-color);
        }
        
        .notification.info {
            background-color: var(--primary-color);
        }
        
        footer {
            text-align: center;
            margin-top: 40px;
            padding: 20px;
            color: #777;
            font-size: 0.9rem;
        }
        
        @media (max-width: 768px) {
            .main-content {
                grid-template-columns: 1fr;
            }
            
            .header-content {
                flex-direction: column;
                gap: 15px;
            }
            
            nav ul {
                flex-wrap: wrap;
                justify-content: center;
            }
            
            .data-management {
                flex-direction: column;
            }
        }
    </style>
</head>
<body>
    <header>
        <div class="container">
            <div class="header-content">
                <div class="logo">
                    <i class="fas fa-paw"></i>
                    <h1>我的宠物日记</h1>
                </div>
                <nav>
                    <ul>
                        <li><a href="#" class="active">日记</a></li>
                        <li><a href="#" id="stats-link">统计</a></li>
                        <li><a href="#" id="photos-link">相册</a></li>
                        <li><a href="#" id="share-link">分享</a></li>
                    </ul>
                </nav>
            </div>
        </div>
    </header>
    
    <div class="container">
        <div class="main-content">
            <div class="sidebar">
                <div class="card pet-profile">
                    <img src="https://images.unsplash.com/photo-1543466835-00a7907e9de1?ixlib=rb-1.2.1&auto=format&fit=crop&w=500&q=60" alt="宠物头像" class="pet-avatar">
                    <h2 class="pet-name" id="pet-name">小黄</h2>
                    <p class="pet-breed" id="pet-breed">金毛寻回犬 · 3岁</p>
                    <div class="pet-stats">
                        <div class="stat">
                            <div class="stat-value" id="entries-count">0</div>
                            <div class="stat-label">日记数量</div>
                        </div>
                        <div class="stat">
                            <div class="stat-value" id="avg-mood">0</div>
                            <div class="stat-label">平均心情</div>
                        </div>
                    </div>
                </div>
                
                <div class="card">
                    <div class="card-header">
                        <h3 class="card-title">快速添加</h3>
                    </div>
                    <div class="entry-form">
                        <div class="form-group">
                            <label for="entry-date">日期</label>
                            <input type="date" id="entry-date" class="form-control" value="">
                        </div>
                        <div class="form-group">
                            <label for="entry-title">活动标题</label>
                            <input type="text" id="entry-title" class="form-control" placeholder="例如：公园散步">
                        </div>
                        <div class="form-group">
                            <label>心情</label>
                            <div class="mood-selector">
                                <div class="mood-option" data-mood="1">
                                    <i class="fas fa-frown"></i>
                                    <div>难过</div>
                                </div>
                                <div class="mood-option" data-mood="2">
                                    <i class="fas fa-meh"></i>
                                    <div>一般</div>
                                </div>
                                <div class="mood-option" data-mood="3">
                                    <i class="fas fa-smile"></i>
                                    <div>开心</div>
                                </div>
                                <div class="mood-option selected" data-mood="4">
                                    <i class="fas fa-laugh"></i>
                                    <div>兴奋</div>
                                </div>
                                <div class="mood-option" data-mood="5">
                                    <i class="fas fa-grin-hearts"></i>
                                    <div>超开心</div>
                                </div>
                            </div>
                        </div>
                        <div class="form-group">
                            <label for="entry-content">日记内容</label>
                            <textarea id="entry-content" class="form-control" placeholder="记录今天和小黄的有趣时刻..."></textarea>
                        </div>
                        <button class="btn" id="add-entry-btn">
                            <i class="fas fa-plus"></i> 添加日记
                        </button>
                    </div>
                </div>
                
                <div class="card">
                    <div class="card-header">
                        <h3 class="card-title">数据管理</h3>
                    </div>
                    <div class="data-management">
                        <button class="btn btn-secondary" id="export-data-btn">
                            <i class="fas fa-download"></i> 导出数据
                        </button>
                        <button class="btn btn-secondary" id="import-data-btn">
                            <i class="fas fa-upload"></i> 导入数据
                        </button>
                        <button class="btn btn-secondary" id="clear-data-btn">
                            <i class="fas fa-trash"></i> 清空数据
                        </button>
                    </div>
                </div>
            </div>
            
            <div class="content">
                <div class="card">
                    <div class="card-header">
                        <h3 class="card-title">最近日记</h3>
                        <button class="btn" id="filter-entries-btn">
                            <i class="fas fa-filter"></i> 筛选
                        </button>
                    </div>
                    <div class="entries-list" id="entries-list">
                        <!-- 日记条目将通过JavaScript动态添加 -->
                    </div>
                </div>
                
                <div class="card">
                    <div class="card-header">
                        <h3 class="card-title">心情趋势</h3>
                    </div>
                    <div class="chart-container">
                        <canvas id="mood-chart"></canvas>
                    </div>
                </div>
                
                <div class="card">
                    <div class="card-header">
                        <h3 class="card-title">活动类型分布</h3>
                    </div>
                    <div class="chart-container">
                        <canvas id="activity-chart"></canvas>
                    </div>
                </div>
                
                <div class="card">
                    <div class="card-header">
                        <h3 class="card-title">最近照片</h3>
                        <button class="btn" id="upload-photo-btn">
                            <i class="fas fa-camera"></i> 上传照片
                        </button>
                    </div>
                    <div class="photos-grid" id="photos-grid">
                        <!-- 照片将通过JavaScript动态添加 -->
                    </div>
                </div>
            </div>
        </div>
    </div>

    <footer>
        <div class="container">
            <p>我的宠物日记 - 记录与宠物共度的美好时光</p>
            <p>数据保存在您的浏览器本地，请定期导出备份</p>
        </div>
    </footer>

    <div id="notification" class="notification"></div>

    <input type="file" id="import-file-input" accept=".json" style="display: none;">
    <input type="file" id="photo-upload-input" accept="image/*" multiple style="display: none;">

    <script>
        // 数据存储键名
        const STORAGE_KEYS = {
            ENTRIES: 'petDiaryEntries',
            PET_INFO: 'petInfo',
            PHOTOS: 'petPhotos'
        };

        // 初始化数据
        const sampleEntries = [
            {
                id: 1,
                date: "2023-11-15",
                title: "公园散步",
                mood: 4,
                content: "今天带小黄去了新开的宠物友好公园，它特别喜欢那里的草坪，跑来跑去特别开心。还遇到了一只可爱的柯基，它们一起玩了很久。"
            },
            {
                id: 2,
                date: "2023-11-14",
                title: "洗澡日",
                mood: 2,
                content: "每月一次的洗澡日，小黄还是不太喜欢水，但比上次进步了很多。洗完澡后香喷喷的，奖励了它最爱的零食。"
            },
            {
                id: 3,
                date: "2023-11-12",
                title: "训练新技能",
                mood: 5,
                content: "今天教会了小黄'握手'的新技能！它学得很快，只用了半小时就掌握了。真是个聪明的小家伙！"
            },
            {
                id: 4,
                date: "2023-11-10",
                title: "兽医检查",
                mood: 3,
                content: "带小黄去做年度健康检查，一切正常。医生夸它保持得很好，体重也很标准。"
            }
        ];

        const samplePetInfo = {
            name: "小黄",
            breed: "金毛寻回犬",
            age: "3岁"
        };

        const samplePhotos = [
            "https://images.unsplash.com/photo-1587300003388-59208cc962cb?ixlib=rb-1.2.1&auto=format&fit=crop&w=500&q=60",
            "https://images.unsplash.com/photo-1552053831-71594a27632d?ixlib=rb-1.2.1&auto=format&fit=crop&w=500&q=60",
            "https://images.unsplash.com/photo-1560809451-f51131f1871c?ixlib=rb-1.2.1&auto=format&fit=crop&w=500&q=60",
            "https://images.unsplash.com/photo-1588943211346-0908a1fb0b01?ixlib=rb-1.2.1&auto=format&fit=crop&w=500&q=60",
            "https://images.unsplash.com/photo-1593134257782-e89567b77168?ixlib=rb-1.2.1&auto=format&fit=crop&w=500&q=60",
            "https://images.unsplash.com/photo-1593620659530-7f98c53de278?ixlib=rb-1.2.1&auto=format&fit=crop&w=500&q=60"
        ];

        // 应用状态
        let appState = {
            entries: [],
            petInfo: {},
            photos: []
        };

        // 初始化应用
        document.addEventListener('DOMContentLoaded', function() {
            // 设置今天的日期为默认值
            document.getElementById('entry-date').valueAsDate = new Date();
            
            // 加载数据
            loadAppData();
            
            // 初始化UI
            renderEntries();
            updatePetStats();
            renderPhotos();
            initCharts();
            
            // 设置事件监听器
            setupEventListeners();
            
            // 显示欢迎消息
            if (appState.entries.length === 0) {
                showNotification('欢迎使用宠物日记！开始记录您的宠物生活吧。', 'info');
            }
        });

        // 加载应用数据
        function loadAppData() {
            try {
                // 加载日记条目
                const storedEntries = localStorage.getItem(STORAGE_KEYS.ENTRIES);
                if (storedEntries) {
                    appState.entries = JSON.parse(storedEntries);
                } else {
                    appState.entries = [...sampleEntries];
                    saveEntries();
                }
                
                // 加载宠物信息
                const storedPetInfo = localStorage.getItem(STORAGE_KEYS.PET_INFO);
                if (storedPetInfo) {
                    appState.petInfo = JSON.parse(storedPetInfo);
                } else {
                    appState.petInfo = {...samplePetInfo};
                    savePetInfo();
                }
                
                // 加载照片
                const storedPhotos = localStorage.getItem(STORAGE_KEYS.PHOTOS);
                if (storedPhotos) {
                    appState.photos = JSON.parse(storedPhotos);
                } else {
                    appState.photos = [...samplePhotos];
                    savePhotos();
                }
                
                // 更新宠物信息显示
                document.getElementById('pet-name').textContent = appState.petInfo.name;
                document.getElementById('pet-breed').textContent = `${appState.petInfo.breed} · ${appState.petInfo.age}`;
            } catch (error) {
                console.error('加载数据时出错:', error);
                showNotification('加载数据时出错，已恢复默认数据', 'error');
                resetToDefaultData();
            }
        }

        // 重置为默认数据
        function resetToDefaultData() {
            appState.entries = [...sampleEntries];
            appState.petInfo = {...samplePetInfo};
            appState.photos = [...samplePhotos];
            
            saveEntries();
            savePetInfo();
            savePhotos();
            
            renderEntries();
            updatePetStats();
            renderPhotos();
            updateCharts();
        }

        // 保存数据到本地存储
        function saveEntries() {
            localStorage.setItem(STORAGE_KEYS.ENTRIES, JSON.stringify(appState.entries));
        }

        function savePetInfo() {
            localStorage.setItem(STORAGE_KEYS.PET_INFO, JSON.stringify(appState.petInfo));
        }

        function savePhotos() {
            localStorage.setItem(STORAGE_KEYS.PHOTOS, JSON.stringify(appState.photos));
        }

        // 设置事件监听器
        function setupEventListeners() {
            // 心情选择器
            const moodOptions = document.querySelectorAll('.mood-option');
            moodOptions.forEach(option => {
                option.addEventListener('click', function() {
                    moodOptions.forEach(opt => opt.classList.remove('selected'));
                    this.classList.add('selected');
                });
            });
            
            // 添加日记按钮
            document.getElementById('add-entry-btn').addEventListener('click', addNewEntry);
            
            // 数据管理按钮
            document.getElementById('export-data-btn').addEventListener('click', exportData);
            document.getElementById('import-data-btn').addEventListener('click', triggerImport);
            document.getElementById('clear-data-btn').addEventListener('click', clearData);
            
            // 文件输入
            document.getElementById('import-file-input').addEventListener('change', importData);
            document.getElementById('photo-upload-input').addEventListener('change', handlePhotoUpload);
            
            // 上传照片按钮
            document.getElementById('upload-photo-btn').addEventListener('click', triggerPhotoUpload);
            
            // 导航链接
            document.getElementById('stats-link').addEventListener('click', function(e) {
                e.preventDefault();
                document.querySelector('.card:nth-child(2)').scrollIntoView({ behavior: 'smooth' });
            });
            
            document.getElementById('photos-link').addEventListener('click', function(e) {
                e.preventDefault();
                document.querySelector('.card:last-child').scrollIntoView({ behavior: 'smooth' });
            });
            
            document.getElementById('share-link').addEventListener('click', function(e) {
                e.preventDefault();
                shareApp();
            });
        }

        // 渲染日记列表
        function renderEntries() {
            const entriesList = document.getElementById('entries-list');
            
            if (appState.entries.length === 0) {
                entriesList.innerHTML = `
                    <div class="empty-state">
                        <i class="fas fa-book-open"></i>
                        <h3>还没有日记</h3>
                        <p>添加第一条日记开始记录您的宠物生活吧！</p>
                    </div>
                `;
                return;
            }
            
            entriesList.innerHTML = '';
            
            // 按日期排序（最新的在前面）
            const sortedEntries = [...appState.entries].sort((a, b) => new Date(b.date) - new Date(a.date));
            
            sortedEntries.forEach(entry => {
                const entryElement = document.createElement('div');
                entryElement.className = 'entry-item';
                
                // 根据心情值选择对应的图标
                let moodIcon;
                switch(entry.mood) {
                    case 1: moodIcon = 'fa-frown'; break;
                    case 2: moodIcon = 'fa-meh'; break;
                    case 3: moodIcon = 'fa-smile'; break;
                    case 4: moodIcon = 'fa-laugh'; break;
                    case 5: moodIcon = 'fa-grin-hearts'; break;
                    default: moodIcon = 'fa-smile';
                }
                
                entryElement.innerHTML = `
                    <div class="entry-mood">
                        <i class="fas ${moodIcon}"></i>
                    </div>
                    <div class="entry-content">
                        <div class="entry-date">${formatDate(entry.date)}</div>
                        <div class="entry-title">${entry.title}</div>
                        <div>${entry.content}</div>
                    </div>
                    <div class="entry-actions">
                        <button class="entry-action" onclick="deleteEntry(${entry.id})" title="删除">
                            <i class="fas fa-trash"></i>
                        </button>
                    </div>
                `;
                
                entriesList.appendChild(entryElement);
            });
        }

        // 渲染照片
        function renderPhotos() {
            const photosGrid = document.getElementById('photos-grid');
            
            if (appState.photos.length === 0) {
                photosGrid.innerHTML = `
                    <div class="empty-state">
                        <i class="fas fa-camera"></i>
                        <h3>还没有照片</h3>
                        <p>上传第一张照片开始记录您的宠物生活吧！</p>
                    </div>
                `;
                return;
            }
            
            photosGrid.innerHTML = '';
            
            appState.photos.forEach((photo, index) => {
                const photoElement = document.createElement('div');
                photoElement.className = 'photo-item';
                photoElement.innerHTML = `
                    <img src="${photo}" alt="宠物照片" onerror="this.src='https://via.placeholder.com/150?text=图片加载失败'">
                `;
                
                photosGrid.appendChild(photoElement);
            });
        }

        // 添加新日记
        function addNewEntry() {
            const date = document.getElementById('entry-date').value;
            const title = document.getElementById('entry-title').value.trim();
            const content = document.getElementById('entry-content').value.trim();
            const selectedMood = document.querySelector('.mood-option.selected');
            const mood = selectedMood ? parseInt(selectedMood.getAttribute('data-mood')) : 3;
            
            if (!title || !content) {
                showNotification('请填写标题和内容！', 'error');
                return;
            }
            
            if (!date) {
                showNotification('请选择日期！', 'error');
                return;
            }
            
            // 创建新日记对象
            const newEntry = {
                id: Date.now(), // 使用时间戳作为ID
                date: date,
                title: title,
                mood: mood,
                content: content
            };
            
            // 添加到数据数组
            appState.entries.unshift(newEntry);
            
            // 保存到本地存储
            saveEntries();
            
            // 更新UI
            renderEntries();
            updatePetStats();
            updateCharts();
            
            // 重置表单
            document.getElementById('entry-title').value = '';
            document.getElementById('entry-content').value = '';
            
            // 显示成功消息
            showNotification('日记添加成功！', 'success');
        }

        // 删除日记
        function deleteEntry(id) {
            if (confirm('确定要删除这篇日记吗？此操作无法撤销。')) {
                appState.entries = appState.entries.filter(entry => entry.id !== id);
                saveEntries();
                renderEntries();
                updatePetStats();
                updateCharts();
                showNotification('日记已删除', 'info');
            }
        }

        // 更新宠物统计
        function updatePetStats() {
            document.getElementById('entries-count').textContent = appState.entries.length;
            
            if (appState.entries.length > 0) {
                const totalMood = appState.entries.reduce((sum, entry) => sum + entry.mood, 0);
                const avgMood = (totalMood / appState.entries.length).toFixed(1);
                document.getElementById('avg-mood').textContent = avgMood;
            } else {
                document.getElementById('avg-mood').textContent = '0';
            }
        }

        // 初始化图表
        function initCharts() {
            // 心情趋势图表
            const moodCtx = document.getElementById('mood-chart').getContext('2d');
            window.moodChart = new Chart(moodCtx, {
                type: 'line',
                data: getMoodChartData(),
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    scales: {
                        y: {
                            min: 1,
                            max: 5,
                            ticks: {
                                stepSize: 1
                            }
                        }
                    }
                }
            });
            
            // 活动类型分布图表
            const activityCtx = document.getElementById('activity-chart').getContext('2d');
            window.activityChart = new Chart(activityCtx, {
                type: 'doughnut',
                data: getActivityChartData(),
                options: {
                    responsive: true,
                    maintainAspectRatio: false
                }
            });
        }

        // 获取心情图表数据
        function getMoodChartData() {
            if (appState.entries.length === 0) {
                return {
                    labels: [],
                    datasets: [{
                        label: '心情指数',
                        data: [],
                        borderColor: '#7e57c2',
                        backgroundColor: 'rgba(126, 87, 194, 0.1)',
                        tension: 0.3,
                        fill: true
                    }]
                };
            }
            
            // 获取最近7天的数据
            const recentEntries = [...appState.entries]
                .sort((a, b) => new Date(a.date) - new Date(b.date))
                .slice(-7);
            
            return {
                labels: recentEntries.map(entry => formatDate(entry.date, 'short')),
                datasets: [{
                    label: '心情指数',
                    data: recentEntries.map(entry => entry.mood),
                    borderColor: '#7e57c2',
                    backgroundColor: 'rgba(126, 87, 194, 0.1)',
                    tension: 0.3,
                    fill: true
                }]
            };
        }

        // 获取活动图表数据
        function getActivityChartData() {
            if (appState.entries.length === 0) {
                return {
                    labels: ['散步', '玩耍', '训练', '医疗', '美容'],
                    datasets: [{
                        data: [0, 0, 0, 0, 0],
                        backgroundColor: [
                            '#7e57c2',
                            '#ffcc80',
                            '#80deea',
                            '#ef5350',
                            '#66bb6a'
                        ]
                    }]
                };
            }
            
            // 简单的活动类型分类（根据标题关键词）
            const activityTypes = {
                '散步': 0,
                '玩耍': 0,
                '训练': 0,
                '医疗': 0,
                '美容': 0
            };
            
            appState.entries.forEach(entry => {
                const title = entry.title;
                if (title.includes('散步') || title.includes('遛狗') || title.includes('公园')) {
                    activityTypes['散步']++;
                } else if (title.includes('玩耍') || title.includes('游戏') || title.includes('玩具')) {
                    activityTypes['玩耍']++;
                } else if (title.includes('训练') || title.includes('学习') || title.includes('技能')) {
                    activityTypes['训练']++;
                } else if (title.includes('医疗') || title.includes('医生') || title.includes('医院') || title.includes('检查')) {
                    activityTypes['医疗']++;
                } else if (title.includes('美容') || title.includes('洗澡') || title.includes('美容')) {
                    activityTypes['美容']++;
                } else {
                    // 默认归类为玩耍
                    activityTypes['玩耍']++;
                }
            });
            
            return {
                labels: Object.keys(activityTypes),
                datasets: [{
                    data: Object.values(activityTypes),
                    backgroundColor: [
                        '#7e57c2',
                        '#ffcc80',
                        '#80deea',
                        '#ef5350',
                        '#66bb6a'
                    ]
                }]
            };
        }

        // 更新图表
        function updateCharts() {
            if (window.moodChart) {
                window.moodChart.data = getMoodChartData();
                window.moodChart.update();
            }
            
            if (window.activityChart) {
                window.activityChart.data = getActivityChartData();
                window.activityChart.update();
            }
        }

        // 导出数据
        function exportData() {
            try {
                const data = {
                    entries: appState.entries,
                    petInfo: appState.petInfo,
                    photos: appState.photos,
                    exportDate: new Date().toISOString()
                };
                
                const dataStr = JSON.stringify(data, null, 2);
                const dataBlob = new Blob([dataStr], {type: 'application/json'});
                
                const url = URL.createObjectURL(dataBlob);
                const link = document.createElement('a');
                link.href = url;
                link.download = `pet_diary_backup_${new Date().toISOString().split('T')[0]}.json`;
                document.body.appendChild(link);
                link.click();
                document.body.removeChild(link);
                URL.revokeObjectURL(url);
                
                showNotification('数据导出成功！', 'success');
            } catch (error) {
                console.error('导出数据时出错:', error);
                showNotification('导出数据时出错', 'error');
            }
        }

        // 触发导入
        function triggerImport() {
            document.getElementById('import-file-input').click();
        }

        // 导入数据
        function importData(event) {
            const file = event.target.files[0];
            if (!file) return;
            
            const reader = new FileReader();
            reader.onload = function(e) {
                try {
                    const data = JSON.parse(e.target.result);
                    
                    if (confirm('导入数据将覆盖当前所有数据，确定要继续吗？')) {
                        if (data.entries) appState.entries = data.entries;
                        if (data.petInfo) appState.petInfo = data.petInfo;
                        if (data.photos) appState.photos = data.photos;
                        
                        saveEntries();
                        savePetInfo();
                        savePhotos();
                        
                        // 更新UI
                        document.getElementById('pet-name').textContent = appState.petInfo.name;
                        document.getElementById('pet-breed').textContent = `${appState.petInfo.breed} · ${appState.petInfo.age}`;
                        renderEntries();
                        renderPhotos();
                        updatePetStats();
                        updateCharts();
                        
                        showNotification('数据导入成功！', 'success');
                    }
                } catch (error) {
                    console.error('导入数据时出错:', error);
                    showNotification('文件格式错误，无法导入数据。', 'error');
                }
            };
            reader.readAsText(file);
            
            // 重置文件输入
            event.target.value = '';
        }

        // 清空数据
        function clearData() {
            if (confirm('确定要清空所有数据吗？此操作无法撤销！')) {
                localStorage.clear();
                appState.entries = [];
                appState.photos = [];
                
                renderEntries();
                renderPhotos();
                updatePetStats();
                updateCharts();
                
                showNotification('所有数据已清空', 'info');
            }
        }

        // 触发照片上传
        function triggerPhotoUpload() {
            document.getElementById('photo-upload-input').click();
        }

        // 处理照片上传
        function handlePhotoUpload(event) {
            const files = event.target.files;
            if (!files.length) return;
            
            // 由于浏览器安全限制，我们无法直接保存上传的文件到本地存储
            // 这里我们只是模拟上传，实际应用中需要服务器支持
            alert('照片上传功能需要服务器支持。在当前演示中，您可以导出数据以保存您的照片链接。');
            
            // 重置文件输入
            event.target.value = '';
        }

        // 分享应用
        function shareApp() {
            if (navigator.share) {
                navigator.share({
                    title: '我的宠物日记',
                    text: '记录和分享您的宠物日常生活',
                    url: window.location.href
                })
                .then(() => showNotification('分享成功！', 'success'))
                .catch(error => console.log('分享失败:', error));
            } else {
                // 备用方案：复制链接到剪贴板
                navigator.clipboard.writeText(window.location.href)
                    .then(() => showNotification('链接已复制到剪贴板！', 'success'))
                    .catch(err => {
                        console.error('复制失败:', err);
                        showNotification('复制失败，请手动复制链接', 'error');
                    });
            }
        }

        // 显示通知
        function showNotification(message, type = 'info') {
            const notification = document.getElementById('notification');
            notification.textContent = message;
            notification.className = `notification ${type} show`;
            
            setTimeout(() => {
                notification.classList.remove('show');
            }, 3000);
        }

        // 格式化日期
        function formatDate(dateString, format = 'long') {
            const date = new Date(dateString);
            if (format === 'short') {
                return `${date.getMonth() + 1}/${date.getDate()}`;
            } else {
                const options = { year: 'numeric', month: 'long', day: 'numeric' };
                return date.toLocaleDateString('zh-CN', options);
            }
        }
    </script>
</body>
</html>
