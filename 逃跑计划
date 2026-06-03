<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>南宁周末逃跑计划 🎀</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Nunito:wght@400;600;800&display=swap');
        
        body {
            /* 使用可爱的圆润英文字体和系统中文字体 */
            font-family: 'Nunito', -apple-system, BlinkMacSystemFont, "PingFang SC", "Microsoft YaHei", sans-serif;
            /* 制作手账本的波点背景底纹 */
            background-color: #FFF5F7;
            background-image: radial-gradient(#FFD1DC 1.5px, transparent 1.5px);
            background-size: 24px 24px;
        }

        /* 自定义滚动条 */
        ::-webkit-scrollbar { width: 8px; }
        ::-webkit-scrollbar-track { background: #FFF5F7; }
        ::-webkit-scrollbar-thumb { background: #FFB6C1; border-radius: 10px; }
        
        /* 拍立得照片风格 */
        .polaroid {
            background: white;
            padding: 8px 8px 24px 8px;
            box-shadow: 0 4px 6px -1px rgba(255, 182, 193, 0.3), 0 2px 4px -1px rgba(255, 182, 193, 0.2);
            transform: rotate(-2deg);
            transition: transform 0.3s ease;
        }
        .polaroid:hover { transform: rotate(1deg) scale(1.02); z-index: 10; }
        .polaroid-right { transform: rotate(3deg); }
        .polaroid-right:hover { transform: rotate(-1deg) scale(1.02); }

        /* 纸胶带效果 */
        .washi-tape {
            position: absolute;
            width: 90px;
            height: 28px;
            background-color: rgba(255, 182, 193, 0.6);
            top: -12px;
            left: 50%;
            transform: translateX(-50%) rotate(-3deg);
            z-index: 20;
            border-left: 2px dashed rgba(255,255,255,0.6);
            border-right: 2px dashed rgba(255,255,255,0.6);
            backdrop-filter: blur(2px);
        }
        .washi-tape.blue { background-color: rgba(167, 192, 253, 0.6); transform: translateX(-50%) rotate(2deg); }
        .washi-tape.yellow { background-color: rgba(253, 224, 71, 0.6); transform: translateX(-50%) rotate(-1deg); }

        /* 便利贴与复选框 */
        .sticky-note {
            background-color: #FEF9C3;
            box-shadow: 3px 4px 10px rgba(0,0,0,0.05);
            border-bottom-right-radius: 24px 6px;
        }
        .check-item { transition: all 0.2s ease; cursor: pointer; }
        .check-item.done { text-decoration: line-through; color: #a1a1aa; }
    </style>
</head>
<body class="min-h-screen text-gray-700 py-8 px-4 sm:px-8">

    <div class="max-w-2xl mx-auto">
        
        <!-- 头部区域 -->
        <header class="text-center mb-10 relative">
            <div class="absolute -top-6 -left-4 text-4xl animate-bounce" style="animation-duration: 3s;">✨</div>
            <div class="absolute top-10 -right-2 text-3xl animate-pulse">🌸</div>
            
            <div class="inline-block bg-white px-8 py-6 rounded-3xl shadow-sm border-2 border-pink-200 border-dashed relative">
                <div class="absolute -top-3 left-1/2 transform -translate-x-1/2 bg-pink-400 text-white text-xs font-bold px-3 py-1 rounded-full shadow-md tracking-wider">
                    WEEKEND ESCAPE
                </div>
                <h1 class="text-3xl sm:text-4xl font-extrabold text-pink-500 tracking-tight mb-2 mt-2">
                    🎀 南宁 48h 逃跑计划
                </h1>
                <h2 class="text-lg text-pink-400 font-medium mb-4">
                    带上定位！傻瓜式周末打卡日记 📝
                </h2>
                <p class="text-sm text-gray-500 leading-relaxed max-w-sm mx-auto">
                    周五下班就出发！吃住行详细地址已备好，直接复制进导航，带上闺蜜无脑冲就对了~ 💕
                </p>
                
                <div class="flex flex-wrap justify-center gap-2 mt-4 text-xs font-semibold">
                    <span class="bg-indigo-100 text-indigo-600 px-3 py-1.5 rounded-full"># 详细到门牌号</span>
                    <span class="bg-pink-100 text-pink-600 px-3 py-1.5 rounded-full"># 绝美民宿</span>
                    <span class="bg-blue-100 text-blue-600 px-3 py-1.5 rounded-full"># 拍照绝绝子</span>
                </div>
            </div>
        </header>

        <!-- 行李备忘录 -->
        <section class="mb-12 flex justify-center">
            <div class="sticky-note relative p-6 w-full max-w-sm rounded-lg border border-yellow-200 transform rotate-1 hover:rotate-0 transition-transform">
                <div class="washi-tape yellow"></div>
                <h3 class="text-xl font-bold text-yellow-700 mb-4 text-center flex items-center justify-center gap-2">
                    <span>📋</span> 出发前清单
                </h3>
                <ul class="space-y-3 text-gray-700 font-medium text-sm">
                    <li class="check-item flex items-center gap-3" onclick="toggleCheck(this)">
                        <input type="checkbox" class="w-4 h-4 text-yellow-500 rounded border-yellow-400 focus:ring-yellow-500 pointer-events-none">
                        <span>身份证、学生证 (青秀山半价)</span>
                    </li>
                    <li class="check-item flex items-center gap-3" onclick="toggleCheck(this)">
                        <input type="checkbox" class="w-4 h-4 text-yellow-500 rounded border-yellow-400 focus:ring-yellow-500 pointer-events-none">
                        <span>充电宝、小风扇 (南宁天气热情🔥)</span>
                    </li>
                    <li class="check-item flex items-center gap-3" onclick="toggleCheck(this)">
                        <input type="checkbox" class="w-4 h-4 text-yellow-500 rounded border-yellow-400 focus:ring-yellow-500 pointer-events-none">
                        <span>驱蚊液 (去植物园必带！)</span>
                    </li>
                    <li class="check-item flex items-center gap-3" onclick="toggleCheck(this)">
                        <input type="checkbox" class="w-4 h-4 text-yellow-500 rounded border-yellow-400 focus:ring-yellow-500 pointer-events-none">
                        <span>肠胃药 (防嗦粉水土不服💊)</span>
                    </li>
                </ul>
            </div>
        </section>

        <!-- DAY 0 模块 (周五晚) -->
        <section class="mb-12">
            <div class="flex items-center mb-6">
                <div class="bg-gradient-to-r from-indigo-400 to-indigo-300 text-white font-bold py-1 px-4 rounded-l-full rounded-r-full shadow-md flex items-center shadow-indigo-200">
                    <span class="text-xl mr-2">🌙</span>
                    <span>DAY 00 | 星夜出逃</span>
                </div>
                <div class="flex-grow border-t-2 border-indigo-200 border-dashed ml-4"></div>
            </div>

            <div class="relative pl-6 sm:pl-10 border-l-4 border-indigo-100 border-dotted space-y-8 ml-4">
                
                <!-- 行程 1 -->
                <div class="relative">
                    <div class="absolute -left-[38px] sm:-left-[54px] top-0 bg-white border-4 border-indigo-100 text-xl rounded-full w-10 h-10 flex items-center justify-center shadow-sm">🚄</div>
                    <div class="bg-white p-5 rounded-2xl shadow-sm border border-indigo-50 hover:shadow-md transition-shadow">
                        <div class="flex items-baseline justify-between mb-2">
                            <h4 class="font-bold text-lg text-gray-800">19:30 快乐启程</h4>
                            <span class="text-xs font-bold text-indigo-500 bg-indigo-50 px-2 py-1 rounded-lg">逃离工位</span>
                        </div>
                        <p class="text-sm text-gray-600 leading-relaxed mb-3">
                            周五下班直接冲向高铁站！买票首选抵达<strong>南宁东站</strong>的车次，因为离市区近，地铁交通更方便。
                        </p>
                        <!-- 地址卡片 -->
                        <div class="mt-3 bg-indigo-50/50 p-3 rounded-xl border border-indigo-100 flex items-start text-xs text-gray-600">
                            <span class="text-indigo-400 mr-2 text-sm">💡</span>
                            <div>
                                <strong class="text-gray-700 block mb-0.5">交通贴士：</strong>
                                出高铁后直接根据指示牌去坐地铁1号线，南宁地铁可以扫码或刷支付宝，无需排队买票。
                            </div>
                        </div>
                    </div>
                </div>

                <!-- 行程 2 -->
                <div class="relative">
                    <div class="absolute -left-[38px] sm:-left-[54px] top-0 bg-white border-4 border-indigo-100 text-xl rounded-full w-10 h-10 flex items-center justify-center shadow-sm">🏨</div>
                    <div class="bg-white p-5 rounded-2xl shadow-sm border border-indigo-50 hover:shadow-md transition-shadow">
                        <div class="flex items-baseline justify-between mb-2">
                            <h4 class="font-bold text-lg text-gray-800">22:30 入住仙女基地</h4>
                            <span class="text-xs font-bold text-blue-500 bg-blue-50 px-2 py-1 rounded-lg">安顿休息</span>
                        </div>
                        <p class="text-sm text-gray-600 leading-relaxed">
                            强烈建议住在<strong>朝阳广场</strong>或<strong>三街两巷</strong>附近！这里是市中心，去吃夜市、逛街、搭地铁都超级方便。挑一家带浴缸的法式复古民宿，美美睡一觉！
                        </p>
                        <!-- 地址卡片 -->
                        <div class="mt-3 bg-indigo-50/50 p-3 rounded-xl border border-indigo-100 flex items-start text-xs text-gray-600">
                            <span class="text-indigo-400 mr-2 text-sm">📍</span>
                            <div>
                                <strong class="text-gray-700 block mb-0.5">住宿推荐与定位：</strong>
                                推荐搜索【漫居·江景/法式复古】类民宿，或者【桔子酒店(朝阳广场店)】。<br>
                                🗺️ 商圈坐标：兴宁区朝阳路与民生路交汇处（近地铁1/2号线朝阳广场站）
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- DAY 1 模块 -->
        <section class="mb-12">
            <div class="flex items-center mb-6">
                <div class="bg-gradient-to-r from-pink-400 to-pink-300 text-white font-bold py-1 px-4 rounded-l-full rounded-r-full shadow-md flex items-center shadow-pink-200">
                    <span class="text-xl mr-2">💖</span>
                    <span>DAY 01 | 老城与晚风</span>
                </div>
                <div class="flex-grow border-t-2 border-pink-200 border-dashed ml-4"></div>
            </div>

            <div class="relative pl-6 sm:pl-10 border-l-4 border-pink-100 border-dotted space-y-8 ml-4">
                
                <div class="relative">
                    <div class="absolute -left-[38px] sm:-left-[54px] top-0 bg-white border-4 border-pink-100 text-xl rounded-full w-10 h-10 flex items-center justify-center shadow-sm">🍜</div>
                    <div class="bg-white p-5 rounded-2xl shadow-sm border border-pink-50 hover:shadow-md transition-shadow">
                        <div class="flex items-baseline justify-between mb-2">
                            <h4 class="font-bold text-lg text-gray-800">10:30 嗦粉大业</h4>
                            <span class="text-xs font-bold text-pink-400 bg-pink-50 px-2 py-1 rounded-lg">唤醒味蕾</span>
                        </div>
                        <p class="text-sm text-gray-600 leading-relaxed mb-3">
                            睡到自然醒，出门直奔南宁非遗美食——老友粉！酸辣鲜香，再加一份脆皮碎肉，绝了！吃完在路边买一份拌了辣椒盐的芒果“酸嘢”解腻。
                        </p>
                        <div class="mt-3 bg-pink-50/50 p-3 rounded-xl border border-pink-100 flex items-start text-xs text-gray-600">
                            <span class="text-pink-400 mr-2 text-sm">📍</span>
                            <div>
                                <strong class="text-gray-700 block mb-0.5">导航地址：舒记老友粉 (七星路总店)</strong>
                                🗺️ 青秀区七星路44号<br>
                                💡 点单攻略：老友猪肉粉/老友牛肉粉 + 必加配菜（鹌鹑蛋、油条）
                            </div>
                        </div>
                    </div>
                </div>

                <div class="relative">
                    <div class="absolute -left-[38px] sm:-left-[54px] top-0 bg-white border-4 border-pink-100 text-xl rounded-full w-10 h-10 flex items-center justify-center shadow-sm">📸</div>
                    <div class="bg-white p-5 rounded-2xl shadow-sm border border-pink-50 hover:shadow-md transition-shadow">
                        <div class="flex items-baseline justify-between mb-2">
                            <h4 class="font-bold text-lg text-gray-800">14:00 矿坑废土大片</h4>
                            <span class="text-xs font-bold text-teal-500 bg-teal-50 px-2 py-1 rounded-lg">出片圣地</span>
                        </div>
                        <p class="text-sm text-gray-600 leading-relaxed mb-4">
                            吃饱喝足去园博园里的“矿坑花园”。下沉式悬崖瀑布+极简工业风，穿上酷酷的黑裙子或辣妹装，随便一拍就是暗黑杂志风！
                        </p>
                        <div class="mt-3 mb-4 bg-pink-50/50 p-3 rounded-xl border border-pink-100 flex items-start text-xs text-gray-600">
                            <span class="text-pink-400 mr-2 text-sm">📍</span>
                            <div>
                                <strong class="text-gray-700 block mb-0.5">导航地址：南宁园博园-矿坑花园</strong>
                                🗺️ 邕宁区蒲兴大道20号（建议打车前往）<br>
                                💡 游玩贴士：园区超大，进门一定要花 20r 租观光车，保存体力！
                            </div>
                        </div>
                        <div class="w-48 mx-auto polaroid relative">
                            <div class="washi-tape"></div>
                            <img src="https://placehold.co/400x300/FFE4E1/FF69B4?text=Click!+📸" alt="矿坑花园" class="w-full h-auto rounded-sm">
                        </div>
                    </div>
                </div>

                <div class="relative">
                    <div class="absolute -left-[38px] sm:-left-[54px] top-0 bg-white border-4 border-pink-100 text-xl rounded-full w-10 h-10 flex items-center justify-center shadow-sm">🏮</div>
                    <div class="bg-white p-5 rounded-2xl shadow-sm border border-pink-50 hover:shadow-md transition-shadow">
                        <div class="flex items-baseline justify-between mb-2">
                            <h4 class="font-bold text-lg text-gray-800">19:30 苗疆少女夜游</h4>
                            <span class="text-xs font-bold text-red-400 bg-red-50 px-2 py-1 rounded-lg">沉浸式变装</span>
                        </div>
                        <p class="text-sm text-gray-600 leading-relaxed">
                            夜幕降临回到市中心。在青砖黛瓦的古巷子里，找一家旅拍店做个苗族或壮族造型，化身满身银饰闪闪发光的苗疆少女，拍氛围感夜景！
                        </p>
                        <div class="mt-3 bg-pink-50/50 p-3 rounded-xl border border-pink-100 flex items-start text-xs text-gray-600">
                            <span class="text-pink-400 mr-2 text-sm">📍</span>
                            <div>
                                <strong class="text-gray-700 block mb-0.5">导航地址：三街两巷历史文化街区</strong>
                                🗺️ 兴宁区民族大道37号（靠近市中心，步行或骑共享单车即达）<br>
                                💡 晚餐建议：可以在街区内的【建政路夜市摊】吃烤生蚝、卷筒粉。
                            </div>
                        </div>
                    </div>
                </div>

            </div>
        </section>

        <!-- DAY 2 模块 -->
        <section class="mb-10">
            <div class="flex items-center mb-6">
                <div class="bg-gradient-to-r from-purple-400 to-purple-300 text-white font-bold py-1 px-4 rounded-l-full rounded-r-full shadow-md flex items-center shadow-purple-200">
                    <span class="text-xl mr-2">🌿</span>
                    <span>DAY 02 | 森林与咖啡</span>
                </div>
                <div class="flex-grow border-t-2 border-purple-200 border-dashed ml-4"></div>
            </div>

            <div class="relative pl-6 sm:pl-10 border-l-4 border-purple-100 border-dotted space-y-8 ml-4">
                
                <div class="relative">
                    <div class="absolute -left-[38px] sm:-left-[54px] top-0 bg-white border-4 border-purple-100 text-xl rounded-full w-10 h-10 flex items-center justify-center shadow-sm">🧚‍♀️</div>
                    <div class="bg-white p-5 rounded-2xl shadow-sm border border-purple-50 hover:shadow-md transition-shadow">
                        <div class="flex items-baseline justify-between mb-2">
                            <h4 class="font-bold text-lg text-gray-800">09:30 绿野寻光</h4>
                            <span class="text-xs font-bold text-green-500 bg-green-50 px-2 py-1 rounded-lg">森系精灵</span>
                        </div>
                        <p class="text-sm text-gray-600 leading-relaxed mb-4">
                            早起去青秀山的“荫生植物园”！这里到处是喷雾和巨型蕨类，早晨的光线穿透树叶，绝美丁达尔效应，穿白裙子去当森林精灵~
                        </p>
                        <div class="mt-3 mb-4 bg-purple-50/50 p-3 rounded-xl border border-purple-100 flex items-start text-xs text-gray-600">
                            <span class="text-purple-400 mr-2 text-sm">📍</span>
                            <div>
                                <strong class="text-gray-700 block mb-0.5">导航地址：青秀山风景区 (北门)</strong>
                                🗺️ 青秀区凤岭南路6号<br>
                                💡 防坑指南：必须从【北门】进！进门后花 5r 坐小火车直达“荫生植物园”，少走弯路。
                            </div>
                        </div>
                        <div class="w-48 mx-auto polaroid polaroid-right relative">
                            <div class="washi-tape blue"></div>
                            <img src="https://placehold.co/400x300/E0F8E9/2E8B57?text=Forest+Vibes" alt="青秀山" class="w-full h-auto rounded-sm">
                        </div>
                    </div>
                </div>

                <div class="relative">
                    <div class="absolute -left-[38px] sm:-left-[54px] top-0 bg-white border-4 border-purple-100 text-xl rounded-full w-10 h-10 flex items-center justify-center shadow-sm">🍧</div>
                    <div class="bg-white p-5 rounded-2xl shadow-sm border border-purple-50 hover:shadow-md transition-shadow">
                        <div class="flex items-baseline justify-between mb-2">
                            <h4 class="font-bold text-lg text-gray-800">13:00 桂菜打卡</h4>
                            <span class="text-xs font-bold text-orange-400 bg-orange-50 px-2 py-1 rounded-lg">精致干饭</span>
                        </div>
                        <p class="text-sm text-gray-600 leading-relaxed">
                            下山后打车去万象城吃一顿正宗又环境好的新派桂菜。必点巴马烤香猪（皮超级脆！）和老友鱼，体验精致版的广西味道。
                        </p>
                        <div class="mt-3 bg-purple-50/50 p-3 rounded-xl border border-purple-100 flex items-start text-xs text-gray-600">
                            <span class="text-purple-400 mr-2 text-sm">📍</span>
                            <div>
                                <strong class="text-gray-700 block mb-0.5">导航地址：桂小厨 (万象城店)</strong>
                                🗺️ 青秀区民族大道136号万象城 L4 层
                            </div>
                        </div>
                    </div>
                </div>

                <div class="relative">
                    <div class="absolute -left-[38px] sm:-left-[54px] top-0 bg-white border-4 border-purple-100 text-xl rounded-full w-10 h-10 flex items-center justify-center shadow-sm">☕</div>
                    <div class="bg-white p-5 rounded-2xl shadow-sm border border-purple-50 hover:shadow-md transition-shadow">
                        <div class="flex items-baseline justify-between mb-2">
                            <h4 class="font-bold text-lg text-gray-800">15:00 咖啡慢时光</h4>
                            <span class="text-xs font-bold text-amber-500 bg-amber-50 px-2 py-1 rounded-lg">工业风街区</span>
                        </div>
                        <p class="text-sm text-gray-600 leading-relaxed">
                            下午来到百益上河城。这里由老厂房改造，红砖墙超适合街拍。找一家顺眼的独立咖啡馆，点一杯广西独有的**水牛奶拿铁**，甜丝丝的超好喝。
                        </p>
                        <div class="mt-3 bg-purple-50/50 p-3 rounded-xl border border-purple-100 flex items-start text-xs text-gray-600">
                            <span class="text-purple-400 mr-2 text-sm">📍</span>
                            <div>
                                <strong class="text-gray-700 block mb-0.5">导航地址：百益·上河城</strong>
                                🗺️ 江南区亭洪路45号<br>
                                💡 伴手礼：可以在这边买些袋装的轩妈蛋黄酥或水牛奶带给同事。
                            </div>
                        </div>
                    </div>
                </div>

                <div class="relative">
                    <div class="absolute -left-[38px] sm:-left-[54px] top-0 bg-white border-4 border-purple-100 text-xl rounded-full w-10 h-10 flex items-center justify-center shadow-sm">🚉</div>
                    <div class="bg-white p-5 rounded-2xl shadow-sm border border-purple-50 hover:shadow-md transition-shadow">
                        <div class="flex items-baseline justify-between mb-2">
                            <h4 class="font-bold text-lg text-gray-800">18:00 满载而归</h4>
                            <span class="text-xs font-bold text-rose-500 bg-rose-50 px-2 py-1 rounded-lg">下次见啦</span>
                        </div>
                        <p class="text-sm text-gray-600 leading-relaxed">
                            带着满手机的人生照片、吃得饱饱的肚子，坐上返程的高铁。完美结束 48 小时的出逃计划！👋💕
                        </p>
                    </div>
                </div>

            </div>
        </section>

        <!-- 底部 -->
        <footer class="text-center mt-12 pb-8">
            <div class="inline-block bg-white/60 backdrop-blur-sm px-6 py-3 rounded-full border border-pink-100 shadow-sm text-sm font-medium text-pink-400">
                ⭐ 下周一也要做个元气打工人噢 ⭐
            </div>
            <div class="mt-4 text-xs text-gray-400 flex justify-center items-center space-x-1">
                <span>Made with</span>
                <span class="text-red-400 animate-pulse">❤</span>
                <span>for Nanning Escape</span>
            </div>
        </footer>

    </div>

    <script>
        function toggleCheck(element) {
            // 切换完成样式的 class
            element.classList.toggle('done');
            // 同步切换复选框的状态
            const checkbox = element.querySelector('input[type="checkbox"]');
            checkbox.checked = !checkbox.checked;
        }
    </script>
</body>
</html>
