<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>成語大師 - 六年級專屬學習平台</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/animate.css/4.1.1/animate.min.css"/>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@400;500;700;900&display=swap');
        
        :root {
            --primary: #2563eb;
            --secondary: #f59e0b;
            --bg-light: #f8fafc;
        }

        body { 
            font-family: 'Noto Sans TC', sans-serif; 
            background-color: var(--bg-light);
            color: #1e293b;
        }

        /* 翻卡動畫特效 */
        .flip-card { perspective: 1000px; height: 220px; }
        .flip-card-inner { 
            position: relative; width: 100%; height: 100%; 
            transition: transform 0.6s cubic-bezier(0.4, 0, 0.2, 1); 
            transform-style: preserve-3d; 
        }
        .flip-card.is-flipped .flip-card-inner { transform: rotateY(180deg); }
        .flip-card-front, .flip-card-back { 
            position: absolute; width: 100%; height: 100%; 
            backface-visibility: hidden; border-radius: 1.25rem;
            display: flex; flex-direction: column; align-items: center; justify-content: center;
            padding: 1.5rem; box-shadow: 0 4px 6px -1px rgb(0 0 0 / 0.1);
        }
        .flip-card-front { background: white; border: 2px solid #e2e8f0; }
        .flip-card-back { 
            background: linear-gradient(135deg, #1e40af, #3b82f6); 
            color: white; transform: rotateY(180deg); 
        }

        /* 選項按鈕懸停 */
        .option-btn {
            transition: all 0.2s ease;
            border: 2px solid #f1f5f9;
        }
        .option-btn:hover:not(:disabled) {
            transform: translateY(-2px);
            border-color: var(--primary);
            background-color: #eff6ff;
        }

        .glass-morphism {
            background: rgba(255, 255, 255, 0.9);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.2);
        }

        /* 自定義捲軸 */
        ::-webkit-scrollbar { width: 8px; }
        ::-webkit-scrollbar-track { background: #f1f5f9; }
        ::-webkit-scrollbar-thumb { background: #cbd5e1; border-radius: 10px; }
    </style>
</head>
<body class="min-h-screen flex flex-col">

    <!-- 導航欄 -->
    <nav class="sticky top-0 z-50 glass-morphism shadow-sm px-6 py-4">
        <div class="max-w-6xl mx-auto flex justify-between items-center">
            <div class="flex items-center space-x-2">
                <span class="text-2xl">📚</span>
                <h1 class="text-xl font-black text-blue-700 tracking-tight">成語大師 <span class="text-sm font-normal text-gray-500">v2.0</span></h1>
            </div>
            <div class="hidden md:flex space-x-1 bg-gray-100 p-1 rounded-xl">
                <button onclick="changeTab('learn')" id="tab-learn" class="px-5 py-2 rounded-lg font-bold transition-all bg-white text-blue-600 shadow-sm">互動學習</button>
                <button onclick="changeTab('test')" id="tab-test" class="px-5 py-2 rounded-lg font-bold transition-all text-gray-600 hover:bg-gray-200">測驗挑戰</button>
            </div>
            <div class="flex items-center text-sm font-bold text-orange-600">
                最高分：<span id="high-score">0</span>
            </div>
        </div>
    </nav>

    <main class="flex-grow max-w-6xl mx-auto w-full p-4 md:p-8">
        
        <!-- 學習頁面 -->
        <section id="section-learn" class="animate__animated animate__fadeIn">
            <div class="mb-8 text-center">
                <h2 class="text-3xl font-extrabold text-slate-800 mb-2">精選 20 個核心成語</h2>
                <p class="text-slate-500">點擊卡片翻轉，掌握詞義與實際應用例句。</p>
            </div>
            <div id="learn-container" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-6">
                <!-- 由 JS 生成卡片 -->
            </div>
        </section>

        <!-- 測驗菜單頁面 -->
        <section id="section-test-menu" class="hidden animate__animated animate__fadeIn">
            <div class="max-w-2xl mx-auto mt-10">
                <div class="bg-white rounded-3xl p-8 shadow-xl border border-blue-50 text-center">
                    <div class="w-20 h-20 bg-blue-100 rounded-full flex items-center justify-center mx-auto mb-6 text-4xl">🎯</div>
                    <h2 class="text-3xl font-bold text-slate-800 mb-4">準備好接受挑戰了嗎？</h2>
                    <p class="text-slate-500 mb-8">選擇一個模式開始測驗，每場測驗包含 10 個隨機題目。</p>
                    
                    <div class="grid grid-cols-1 gap-4">
                        <button onclick="startQuiz('definition')" class="group relative overflow-hidden bg-blue-600 p-6 rounded-2xl text-white font-bold text-xl hover:bg-blue-700 transition-all shadow-lg hover:shadow-blue-200">
                            <span class="relative z-10">📖 解釋辨析測驗</span>
                            <div class="absolute right-[-10px] bottom-[-10px] text-6xl opacity-10 group-hover:scale-110 transition-transform">Book</div>
                        </button>
                        <button onclick="startQuiz('sentence')" class="group relative overflow-hidden bg-orange-500 p-6 rounded-2xl text-white font-bold text-xl hover:bg-orange-600 transition-all shadow-lg hover:shadow-orange-200">
                            <span class="relative z-10">✍️ 活用例句填空</span>
                            <div class="absolute right-[-10px] bottom-[-10px] text-6xl opacity-10 group-hover:scale-110 transition-transform">Pencil</div>
                        </button>
                    </div>
                </div>
            </div>
        </section>

        <!-- 測驗進行頁面 -->
        <section id="section-quiz-active" class="hidden animate__animated animate__fadeIn">
            <div class="max-w-3xl mx-auto">
                <div class="flex justify-between items-end mb-4">
                    <div>
                        <span id="quiz-mode-tag" class="px-3 py-1 rounded-md text-xs font-bold uppercase tracking-widest bg-blue-100 text-blue-700">模式載入中</span>
                        <h3 class="text-slate-400 text-sm font-bold mt-2">QUESTION <span id="q-current">1</span>/10</h3>
                    </div>
                    <div class="text-right">
                        <div class="text-xs text-slate-400 font-bold mb-1">CURRENT SCORE</div>
                        <div class="text-2xl font-black text-orange-500" id="q-score">0</div>
                    </div>
                </div>

                <div class="bg-white rounded-3xl shadow-2xl overflow-hidden border border-slate-100">
                    <div class="h-2 bg-slate-100 w-full">
                        <div id="progress-bar" class="h-full bg-blue-500 transition-all duration-500" style="width: 10%;"></div>
                    </div>
                    
                    <div class="p-8 md:p-12">
                        <div class="min-h-[120px] flex items-center justify-center text-center mb-10">
                            <h2 id="q-text" class="text-2xl md:text-3xl font-bold text-slate-800 leading-relaxed italic">題目加載中...</h2>
                        </div>
                        
                        <div id="q-options" class="grid grid-cols-1 gap-4">
                            <!-- 選項 -->
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- 測驗結果頁面 -->
        <section id="section-results" class="hidden animate__animated animate__zoomIn">
            <div class="max-w-3xl mx-auto text-center">
                <div class="bg-white rounded-3xl p-10 shadow-xl border border-slate-100 mb-8">
                    <div id="result-icon" class="text-7xl mb-4">🏆</div>
                    <h2 class="text-4xl font-black text-slate-800 mb-2">測驗完成！</h2>
                    <div class="flex justify-center items-baseline space-x-2 my-6">
                        <span class="text-7xl font-black text-blue-600" id="res-score">0</span>
                        <span class="text-2xl font-bold text-slate-300">/ 100</span>
                    </div>
                    <p id="res-comment" class="text-lg text-slate-500 font-medium mb-8 italic">做的太棒了！你的成語實力驚人。</p>
                    
                    <div class="flex flex-col sm:flex-row justify-center space-y-3 sm:space-y-0 sm:space-x-4">
                        <button onclick="changeTab('test')" class="px-8 py-3 bg-blue-600 text-white font-bold rounded-xl shadow-lg hover:bg-blue-700 transition">再考一次</button>
                        <button onclick="changeTab('learn')" class="px-8 py-3 bg-slate-100 text-slate-600 font-bold rounded-xl hover:bg-slate-200 transition">回學習區複習</button>
                    </div>
                </div>

                <div id="res-mistakes-container" class="text-left">
                    <h3 class="text-xl font-bold text-red-600 mb-4 flex items-center">
                        <span class="mr-2">💡</span> 重點複習卡 (錯題強化)
                    </h3>
                    <div id="res-mistakes-list" class="grid grid-cols-1 gap-4">
                        <!-- 錯題列表 -->
                    </div>
                </div>
            </div>
        </section>

    </main>

    <footer class="py-8 text-center text-slate-400 text-sm">
        &copy; 2024 成語大師互動學習平台 · 致力於讓學習更有趣
    </footer>

    <!-- Toast Notification -->
    <div id="toast" class="fixed top-24 left-1/2 -translate-x-1/2 z-[100] px-6 py-3 rounded-2xl text-white font-bold shadow-2xl opacity-0 pointer-events-none transition-all duration-300"></div>

    <script>
        // 資料庫
        const idioms = [
            { word: "名副其實", def: "名聲或名稱與實際相符合。", sentence: "這家餐廳的料理美味極了，果然是（　）的美食天堂。", memory: "💡 提示：名聲（名）與實際（實）符合。" },
            { word: "深思熟慮", def: "反覆深入地思考、考慮。", sentence: "在做重大決定之前，一定要經過（　），才不會後悔。", memory: "💡 提示：思考得既『深』且『熟』。" },
            { word: "持之以恆", def: "長久堅持下去，不間斷。", sentence: "學習語言沒有捷徑，唯有（　）地練習才能進步。", memory: "💡 提示：堅持『恆』久不變的心。" },
            { word: "與日俱增", def: "隨著時間的推移而不斷增長。", sentence: "隨著比賽日期接近，選手們的壓力也（　）。", memory: "💡 提示：一天比一天（與日）增加（俱增）。" },
            { word: "迎刃而解", def: "比喻事情很容易解決。", sentence: "只要掌握了問題的關鍵，其他困難都會（　）。", memory: "💡 提示：像刀碰到竹子縫隙就裂開一樣容易。" },
            { word: "鍥而不捨", def: "比喻堅持到底，不輕易放棄。", sentence: "愛迪生憑著（　）的精神，終於發明了電燈。", memory: "💡 提示：雕刻時（鍥）永不停止（不捨）。" },
            { word: "半途而廢", def: "事情做到一半就停止，不能堅持到底。", sentence: "既然已經開始了這項計劃，我們就不能（　）。", memory: "💡 提示：走到一『半』就『廢』棄。" },
            { word: "耳濡目染", def: "形容經常聽到看到，無形中受到影響。", sentence: "出生在醫生世家的他，從小（　），也對醫學產生興趣。", memory: "💡 提示：耳朵被沾濕、眼睛被染色。" },
            { word: "目不暇給", def: "形容眼前美好事物太多，來不及看。", sentence: "百貨公司的商品琳瑯滿目，真讓人（　）。", memory: "💡 提示：眼睛（目）沒有空閒（暇）去給別的看。" },
            { word: "循序漸進", def: "依照次序，有步驟地逐漸推進。", sentence: "運動必須（　），如果運動量突然增加，身體會受不了。", memory: "💡 提示：照順序、慢慢前進。" },
            { word: "自力更生", def: "依靠自己的力量，把事業發展起來。", sentence: "他雖然家境貧困，但憑著（　），終於大學畢業。", memory: "💡 提示：靠自己的力，重新過生活。" },
            { word: "胸有成竹", def: "比喻處事之前已有周詳的考慮和把握。", sentence: "這場考試他準備得很充分，所以（　）地走進考場。", memory: "💡 提示：畫竹前心裡早就有竹子的樣子。" },
            { word: "廢寢忘食", def: "形容專心努力，顧不得睡覺吃飯。", sentence: "為了完成研究報告，哥哥連續幾天（　）地工作。", memory: "💡 提示：丟掉睡覺（廢寢）、忘了吃飯（忘食）。" },
            { word: "舉一反三", def: "學會一件後，能類推懂得相似的其他事。", sentence: "老師誇獎他聰明伶俐，學習東西總能（　）。", memory: "💡 提示：舉出一個例子，能反推三個道理。" },
            { word: "名列前茅", def: "指考試或比賽成績排在前面。", sentence: "他在這次的全國科展中表現優異，成績（　）。", memory: "💡 提示：茅草在古代是行軍的前導。" },
            { word: "得心應手", def: "心裡怎麼想，手就怎麼做。形容技藝純熟。", sentence: "王師傅做了三十年的木工，修椅子這點小事自然是（　）。", memory: "💡 提示：心裡想的，手能完美對應。" },
            { word: "望洋興嘆", def: "比喻因力量不夠而感到無可奈何。", sentence: "這座高山太陡峭了，登山新手只能（　）。", memory: "💡 提示：看著海洋很大，只能嘆氣。" },
            { word: "脫穎而出", def: "比喻人的才能顯露出來。", sentence: "在眾多參賽者中，他憑著優美的嗓音（　）。", memory: "💡 提示：錐子尖端鑽出袋子。" },
            { word: "勤能補拙", def: "勤奮努力可以彌補天資的不足。", sentence: "雖然他反應較慢，但他相信（　），每天都練習到深夜。", memory: "💡 提示：用勤奮補救笨拙。" },
            { word: "一塵不染", def: "形容非常乾淨，也比喻人品純潔。", sentence: "奶奶每天都打掃房子，家裡總是維持得（　）。", memory: "💡 提示：連一點灰塵（塵）都不沾染。" }
        ];

        // 狀態管理
        let currentTab = 'learn';
        let quizState = {
            active: false,
            mode: 'definition',
            questions: [],
            currentIndex: 0,
            score: 0,
            mistakes: []
        };

        // 初始化
        window.onload = () => {
            renderLearnCards();
            updateHighScore();
        };

        // Tab 切換
        function changeTab(tab) {
            currentTab = tab;
            const sections = ['learn', 'test-menu', 'quiz-active', 'results'];
            sections.forEach(s => document.getElementById(`section-${s}`).classList.add('hidden'));
            
            if (tab === 'learn') {
                document.getElementById('section-learn').classList.remove('hidden');
                updateTabUI('learn');
            } else if (tab === 'test') {
                document.getElementById('section-test-menu').classList.remove('hidden');
                updateTabUI('test');
            }
        }

        function updateTabUI(tab) {
            const btnLearn = document.getElementById('tab-learn');
            const btnTest = document.getElementById('tab-test');
            
            if (tab === 'learn') {
                btnLearn.className = "px-5 py-2 rounded-lg font-bold transition-all bg-white text-blue-600 shadow-sm";
                btnTest.className = "px-5 py-2 rounded-lg font-bold transition-all text-gray-600 hover:bg-gray-200";
            } else {
                btnTest.className = "px-5 py-2 rounded-lg font-bold transition-all bg-white text-blue-600 shadow-sm";
                btnLearn.className = "px-5 py-2 rounded-lg font-bold transition-all text-gray-600 hover:bg-gray-200";
            }
        }

        // 渲染學習卡片
        function renderLearnCards() {
            const container = document.getElementById('learn-container');
            container.innerHTML = idioms.map((item, index) => `
                <div class="flip-card animate__animated animate__fadeInUp" style="animation-delay: ${index * 0.05}s">
                    <div class="flip-card-inner" onclick="this.parentElement.classList.toggle('is-flipped')">
                        <div class="flip-card-front">
                            <span class="text-3xl font-black text-blue-800">${item.word}</span>
                            <span class="mt-4 text-xs text-slate-300 font-bold tracking-widest uppercase">Click to flip</span>
                        </div>
                        <div class="flip-card-back text-left">
                            <div class="w-full">
                                <p class="text-xs font-black text-blue-200 uppercase mb-1">Definition</p>
                                <p class="text-sm font-medium leading-relaxed mb-4">${item.def}</p>
                                <p class="text-xs font-black text-blue-200 uppercase mb-1">Example</p>
                                <p class="text-xs italic leading-snug text-blue-50">${item.sentence.replace('（　）', '【' + item.word + '】')}</p>
                            </div>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        // 開始測驗
        function startQuiz(mode) {
            quizState = {
                active: true,
                mode: mode,
                questions: [...idioms].sort(() => Math.random() - 0.5).slice(0, 10),
                currentIndex: 0,
                score: 0,
                mistakes: []
            };

            document.getElementById('section-test-menu').classList.add('hidden');
            document.getElementById('section-quiz-active').classList.remove('hidden');
            
            const tag = document.getElementById('quiz-mode-tag');
            tag.textContent = mode === 'definition' ? '📖 解釋辨析' : '✍️ 活用例句';
            tag.className = mode === 'definition' ? 
                'px-3 py-1 rounded-md text-xs font-bold uppercase tracking-widest bg-blue-100 text-blue-700' :
                'px-3 py-1 rounded-md text-xs font-bold uppercase tracking-widest bg-orange-100 text-orange-700';

            renderQuestion();
        }

        // 渲染題目
        function renderQuestion() {
            const q = quizState.questions[quizState.currentIndex];
            document.getElementById('q-current').textContent = quizState.currentIndex + 1;
            document.getElementById('q-score').textContent = quizState.score * 10;
            document.getElementById('progress-bar').style.width = `${(quizState.currentIndex + 1) * 10}%`;

            const qText = document.getElementById('q-text');
            let correctAnswer = "";
            let pool = [];

            if (quizState.mode === 'definition') {
                qText.textContent = q.word;
                correctAnswer = q.def;
                pool = idioms.filter(i => i.def !== q.def).map(i => i.def);
            } else {
                qText.textContent = q.sentence;
                correctAnswer = q.word;
                pool = idioms.filter(i => i.word !== q.word).map(i => i.word);
            }

            const options = [correctAnswer, ...pool.sort(() => Math.random() - 0.5).slice(0, 3)].sort(() => Math.random() - 0.5);
            
            const optionsContainer = document.getElementById('q-options');
            optionsContainer.innerHTML = options.map(opt => `
                <button onclick="handleAnswer('${opt.replace(/'/g, "\\'")}', this)" class="option-btn w-full text-left p-5 rounded-2xl bg-white text-slate-700 font-bold shadow-sm">
                    ${opt}
                </button>
            `).join('');
        }

        // 處理答案
        function handleAnswer(selected, btn) {
            const q = quizState.questions[quizState.currentIndex];
            const correct = quizState.mode === 'definition' ? q.def : q.word;
            const allBtns = document.querySelectorAll('.option-btn');
            allBtns.forEach(b => b.disabled = true);

            if (selected === correct) {
                quizState.score++;
                btn.classList.add('!bg-green-500', '!text-white', '!border-green-500');
                showToast("正確！", "bg-green-600");
            } else {
                quizState.mistakes.push(q);
                btn.classList.add('!bg-red-500', '!text-white', '!border-red-500', 'animate__animated', 'animate__headShake');
                allBtns.forEach(b => {
                    if (b.textContent.trim() === correct) b.classList.add('!border-green-500', '!bg-green-50', '!text-green-700');
                });
                showToast("加油，記起來！", "bg-red-600");
            }

            setTimeout(() => {
                quizState.currentIndex++;
                if (quizState.currentIndex < 10) {
                    renderQuestion();
                } else {
                    finishQuiz();
                }
            }, 1500);
        }

        // 完成測驗
        function finishQuiz() {
            document.getElementById('section-quiz-active').classList.add('hidden');
            document.getElementById('section-results').classList.remove('hidden');
            
            const finalScore = quizState.score * 10;
            document.getElementById('res-score').textContent = finalScore;
            
            // 儲存高分
            const high = localStorage.getItem('idiom_high_score') || 0;
            if (finalScore > high) {
                localStorage.setItem('idiom_high_score', finalScore);
                updateHighScore();
            }

            // 評價
            const comment = document.getElementById('res-comment');
            if (finalScore === 100) { comment.textContent = "完美！你已經完全掌握這些成語了！"; document.getElementById('result-icon').textContent = "👑"; }
            else if (finalScore >= 80) { comment.textContent = "非常優秀，只差一點點就滿分了！"; document.getElementById('result-icon').textContent = "🥈"; }
            else { comment.textContent = "不錯的嘗試，多複習下面的錯題會進步更快喔！"; document.getElementById('result-icon').textContent = "📝"; }

            // 渲染錯題
            const list = document.getElementById('res-mistakes-list');
            const container = document.getElementById('res-mistakes-container');
            if (quizState.mistakes.length === 0) {
                container.classList.add('hidden');
            } else {
                container.classList.remove('hidden');
                list.innerHTML = quizState.mistakes.map(m => `
                    <div class="bg-white p-6 rounded-2xl border-l-8 border-red-500 shadow-md">
                        <h4 class="text-2xl font-black text-slate-800 mb-2">${m.word}</h4>
                        <p class="text-sm text-slate-600 mb-2"><strong>意思：</strong>${m.def}</p>
                        <p class="text-sm text-slate-500 italic mb-3 bg-slate-50 p-3 rounded-xl border border-slate-100">
                            <strong>例：</strong>${m.sentence.replace('（　）', '<span class="text-red-600 font-bold underline">' + m.word + '</span>')}
                        </p>
                        <p class="text-sm font-bold text-blue-600">${m.memory}</p>
                    </div>
                `).join('');
            }
        }

        function updateHighScore() {
            const high = localStorage.getItem('idiom_high_score') || 0;
            document.getElementById('high-score').textContent = high;
        }

        function showToast(msg, colorClass) {
            const t = document.getElementById('toast');
            t.textContent = msg;
            t.className = `fixed top-24 left-1/2 -translate-x-1/2 z-[100] px-8 py-4 rounded-2xl text-white font-bold shadow-2xl transition-all duration-300 ${colorClass} opacity-100`;
            setTimeout(() => t.classList.replace('opacity-100', 'opacity-0'), 1200);
        }
    </script>
</body>
</html>
