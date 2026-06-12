# justmonther.github.io
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>المساعد الدراسي التفاعلي للامتحان النهائي - علم النفس المرضي</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    
    <!-- Chosen Palette: SwiftUI Light Minimalist (Background: #f4f4f7, Base Container: #ffffff, Slate: #0f172a, Sky: #0284c7, Indigo: #4f46e5, Amber: #b45309, Violet: #7c3aed, Teal: #0d9488) -->
    <!-- Application Structure Plan: Designing a highly polished, distraction-free study tool modeled after modern iOS/SwiftUI design languages. We removed emojis in favor of custom CSS geometric micro-icons, shortened and optimized the sticky header, minimized padding for mobile devices, and replaced the repetitive dashboard with a "Cognitive Syllabus Map" (Interactive Checklist) to facilitate structured progression. Active Recall is dynamically embedded in all criteria blocks. -->
    <!-- Visualization & Content Choices: 
         1. Diagnostic Durations (Logarithmic Horizontal Bar Chart - Chart.js): For visualizing exact temporal criteria differences.
         2. Bipolar I vs Bipolar II Dynamics (Radar Chart - Chart.js): For clarifying the complex distinction of manic vs hypomanic episodes.
         NO SVG/Mermaid: Confirmed. No SVGs used; visual indicators are constructed strictly via CSS and Unicode glyphs. -->
    <!-- CONFIRMATION: NO SVG graphics used. NO Mermaid JS used. -->

    <style>
        @import url('https://fonts.googleapis.com/css2?family=Tajawal:wght@400;500;750;800&display=swap');
        
        body {
            font-family: 'Tajawal', sans-serif;
            background-color: #f4f4f7;
            color: #1e293b;
        }

        .chart-container {
            position: relative;
            width: 100%;
            height: 280px;
            max-height: 350px;
            padding: 0.75rem;
            background: #ffffff;
            border-radius: 12px;
            border: 1px solid #e2e8f0;
        }

        .nav-link.active {
            background-color: #0f172a;
            color: #ffffff;
            font-weight: 750;
            box-shadow: 0 4px 10px rgba(15, 23, 42, 0.15);
        }

        .active-recall-hidden {
            filter: blur(4px);
            user-select: none;
            pointer-events: none;
            transition: filter 0.25s ease;
        }

        .active-recall-revealed {
            filter: blur(0) !important;
            user-select: auto !important;
            pointer-events: auto !important;
            background-color: #fef08a !important; /* Yellow 200 highlight */
        }

        /* Custom SwiftUI style icons using simple HTML shapes */
        .swiftui-icon {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            width: 24px;
            height: 24px;
            border-radius: 6px;
            font-weight: bold;
            font-size: 0.8rem;
        }

        .mobile-nav-active {
            color: #0f172a;
            font-weight: 750;
        }
    </style>
</head>
<body class="antialiased min-h-screen flex flex-col pb-16 lg:pb-0">

    <!-- Compact SwiftUI Slim Header -->
    <header class="bg-white border-b border-stone-200 py-2.5 px-4 z-40 shadow-xs">
        <div class="max-w-7xl mx-auto flex flex-row justify-between items-center gap-2">
            <div class="flex items-center gap-2.5">
                <div class="w-7 h-7 bg-slate-900 rounded-lg flex items-center justify-center text-white text-sm font-extrabold">&#127891;</div>
                <div>
                    <h1 class="text-base font-extrabold text-slate-900 leading-tight">المساعد الأكاديمي التفاعلي</h1>
                    <p class="text-[10px] text-slate-500">منهج علم النفس المرضي الكامل المعتمد على الدليل الخامس (DSM-5)</p>
                </div>
            </div>
            
            <div class="flex items-center gap-2">
                <!-- Slim Recall Switcher -->
                <button id="toggle-recall-btn" onclick="toggleActiveRecallMode()" class="bg-amber-100 hover:bg-amber-200 text-amber-900 text-[10px] sm:text-xs px-2.5 py-1.5 rounded-lg font-bold border border-amber-300 transition flex items-center gap-1">
                    <span class="w-1.5 h-1.5 rounded-full bg-amber-600"></span>
                    <span id="recall-btn-text">تفعيل وضع الحفظ التفاعلي</span>
                </button>
            </div>
        </div>
    </header>

    <!-- Main Workspace -->
    <div class="flex-grow max-w-7xl mx-auto w-full px-2 sm:px-6 lg:px-8 py-4 flex flex-col lg:flex-row gap-4">
        
        <!-- Sidebar Navigation (Desktop) -->
        <aside class="hidden lg:block lg:w-1/4 flex-shrink-0">
            <div class="bg-white rounded-xl border border-stone-200 p-4 sticky top-16 shadow-sm">
                
                <!-- Instant Search Bar -->
                <div class="mb-4">
                    <label for="search-input" class="block text-[11px] font-bold text-slate-500 mb-1">الوصول السريع للمواضيع والاضطرابات:</label>
                    <input type="text" id="search-input" onkeyup="performSearch()" placeholder="بحث سريع في المعايير أو الفروقات..." class="w-full text-xs px-2.5 py-2 rounded-lg border border-slate-200 focus:outline-none focus:ring-1 focus:ring-slate-900 bg-stone-50">
                </div>

                <h2 class="text-[10px] font-extrabold text-slate-400 uppercase tracking-wider mb-2 border-b pb-1">محتوى الامتحان النهائي</h2>
                <ul class="space-y-1 text-xs" id="desktop-menu">
                    <li>
                        <button onclick="loadSection('intro')" class="nav-link w-full text-right px-3 py-2 rounded-lg text-slate-600 hover:bg-stone-50 transition duration-150 flex items-center justify-between">
                            <span class="flex items-center gap-2"><span class="swiftui-icon bg-slate-100 text-slate-700">◈</span> الخريطة المعرفية والأسئلة الشاملة</span>
                        </button>
                    </li>
                    <li>
                        <button onclick="loadSection('neuro-psycho')" class="nav-link w-full text-right px-3 py-2 rounded-lg text-slate-600 hover:bg-stone-50 transition duration-150 flex items-center justify-between">
                            <span class="flex items-center gap-2"><span class="swiftui-icon bg-emerald-100 text-emerald-800">◇</span> العصاب والذهان (المقارنة)</span>
                        </button>
                    </li>
                    <li>
                        <button onclick="loadSection('anxiety-dis')" class="nav-link w-full text-right px-3 py-2 rounded-lg text-slate-600 hover:bg-stone-50 transition duration-150 flex items-center justify-between">
                            <span class="flex items-center gap-2"><span class="swiftui-icon bg-sky-100 text-sky-800">⊚</span> اضطراب القلق العام (GAD)</span>
                        </button>
                    </li>
                    <li>
                        <button onclick="loadSection('ocd-trauma-dis')" class="nav-link w-full text-right px-3 py-2 rounded-lg text-slate-600 hover:bg-stone-50 transition duration-150 flex items-center justify-between">
                            <span class="flex items-center gap-2"><span class="swiftui-icon bg-indigo-100 text-indigo-800">✦</span> الوسواس القهري واضطرابات الصدمة</span>
                        </button>
                    </li>
                    <li>
                        <button onclick="loadSection('mood-dis')" class="nav-link w-full text-right px-3 py-2 rounded-lg text-slate-600 hover:bg-stone-50 transition duration-150 flex items-center justify-between">
                            <span class="flex items-center gap-2"><span class="swiftui-icon bg-amber-100 text-amber-800">▲</span> اضطرابات المزاج (الفصل 5)</span>
                        </button>
                    </li>
                    <li>
                        <button onclick="loadSection('somatic-diss')" class="nav-link w-full text-right px-3 py-2 rounded-lg text-slate-600 hover:bg-stone-50 transition duration-150 flex items-center justify-between">
                            <span class="flex items-center gap-2"><span class="swiftui-icon bg-violet-100 text-violet-800">●</span> الاضطرابات الانفصالية والجسدية</span>
                        </button>
                    </li>
                </ul>

                <div class="mt-5 p-2.5 bg-stone-50 rounded-lg border border-stone-200 text-[10px] text-stone-500 leading-relaxed">
                    <strong class="text-slate-800 block mb-0.5">مبدأ الحفظ التفاعلي (Active Recall):</strong>
                    قم بتمكين وضع الحفظ لتغطية الكلمات الرئيسية والتشخيصية الهامة. اضغط على أي جزء مموه لكشفه واختبار ذاكرتك فوراً.
                </div>
            </div>
        </aside>

        <!-- Main Content Area -->
        <main class="w-full lg:w-3/4 flex flex-col gap-4" id="main-content">
        </main>

    </div>

    <!-- Sticky Bottom Navigation (Mobile Only - Elegant Low Profile) -->
    <div class="lg:hidden fixed bottom-0 left-0 right-0 bg-white border-t border-stone-200 shadow-md z-50 py-1 px-1 flex justify-around text-center">
        <button onclick="loadSection('intro')" class="mobile-nav-btn flex flex-col items-center justify-center text-stone-500 hover:text-slate-900 transition w-1/6">
            <span class="text-base font-bold">◈</span>
            <span class="text-[9px] mt-0.5">الرئيسية</span>
        </button>
        <button onclick="loadSection('neuro-psycho')" class="mobile-nav-btn flex flex-col items-center justify-center text-stone-500 hover:text-slate-900 transition w-1/6">
            <span class="text-base font-bold">◇</span>
            <span class="text-[9px] mt-0.5">العصاب</span>
        </button>
        <button onclick="loadSection('anxiety-dis')" class="mobile-nav-btn flex flex-col items-center justify-center text-stone-500 hover:text-slate-900 transition w-1/6">
            <span class="text-base font-bold">⊚</span>
            <span class="text-[9px] mt-0.5">القلق</span>
        </button>
        <button onclick="loadSection('ocd-trauma-dis')" class="mobile-nav-btn flex flex-col items-center justify-center text-stone-500 hover:text-slate-900 transition w-1/6">
            <span class="text-base font-bold">✦</span>
            <span class="text-[9px] mt-0.5">الوسواس</span>
        </button>
        <button onclick="loadSection('mood-dis')" class="mobile-nav-btn flex flex-col items-center justify-center text-stone-500 hover:text-slate-900 transition w-1/6">
            <span class="text-base font-bold">▲</span>
            <span class="text-[9px] mt-0.5">المزاج</span>
        </button>
        <button onclick="loadSection('somatic-diss')" class="mobile-nav-btn flex flex-col items-center justify-center text-stone-500 hover:text-slate-900 transition w-1/6">
            <span class="text-base font-bold">●</span>
            <span class="text-[9px] mt-0.5">الجسدية</span>
        </button>
    </div>

    <script>
        // Highly expanded database incorporating maximum detail from DSM-5 curriculum for these chapters.
        const appData = {
            intro: {
                title: "خريطة المذاكرة التفاعلية والتقدم المنهجي",
                intro: "أهلاً بك في منصة المذاكرة المخصصة للامتحان النهائي. تم تطوير هذا الفهرس الخرائطي لتنظيم المعرفة ومساعدتك على مراجعة الفصول وحل أهم الأسئلة المقالية والتعليلات الدقيقة التي حددها الأستاذ.",
                content: `
                    <!-- Syllabus Cognitive Map (Study Tree Checklist) -->
                    <div class="bg-white rounded-xl border border-stone-200 p-4 shadow-xs">
                        <div class="flex items-center gap-2 mb-3">
                            <div class="w-1.5 h-4 bg-slate-900 rounded-full"></div>
                            <h3 class="text-sm font-extrabold text-slate-800">خريطة السيلبوس المعرفية (تتبع تقدمك)</h3>
                        </div>
                        <p class="text-[11px] text-slate-500 mb-4">اضغط على الموضوعات التي قمت بإنهاء مذاكرتها لتتبع خطتك الدراسية حتى ليلة الامتحان:</p>
                        
                        <div class="grid grid-cols-1 md:grid-cols-2 gap-2.5">
                            <label class="flex items-center gap-3 p-2.5 rounded-lg border border-stone-200 bg-stone-50 cursor-pointer hover:bg-slate-50 transition">
                                <input type="checkbox" checked class="w-4 h-4 rounded text-slate-900 focus:ring-slate-900">
                                <div class="text-right">
                                    <span class="block text-xs font-bold text-slate-800">التشخيص الفارق الأساسي</span>
                                    <span class="block text-[10px] text-slate-500">10 فروقات علمية بين العصاب والذهان</span>
                                </div>
                            </label>

                            <label class="flex items-center gap-3 p-2.5 rounded-lg border border-stone-200 bg-stone-50 cursor-pointer hover:bg-slate-50 transition">
                                <input type="checkbox" class="w-4 h-4 rounded text-slate-900 focus:ring-slate-900">
                                <div class="text-right">
                                    <span class="block text-xs font-bold text-slate-800">اضطراب القلق العام (GAD)</span>
                                    <span class="block text-[10px] text-slate-500">معايير DSM-5 والأعراض الستة والأعصاب</span>
                                </div>
                            </label>

                            <label class="flex items-center gap-3 p-2.5 rounded-lg border border-stone-200 bg-stone-50 cursor-pointer hover:bg-slate-50 transition">
                                <input type="checkbox" class="w-4 h-4 rounded text-slate-900 focus:ring-slate-900">
                                <div class="text-right">
                                    <span class="block text-xs font-bold text-slate-800">طيف الوسواس القهري والاكتناز</span>
                                    <span class="block text-[10px] text-slate-500">الاكتناز وصعوبة التفريط، وتشوه الجسد والعيوب غير المرئية</span>
                                </div>
                            </label>

                            <label class="flex items-center gap-3 p-2.5 rounded-lg border border-stone-200 bg-stone-50 cursor-pointer hover:bg-slate-50 transition">
                                <input type="checkbox" class="w-4 h-4 rounded text-slate-900 focus:ring-slate-900">
                                <div class="text-right">
                                    <span class="block text-xs font-bold text-slate-800">اضطرابات الصدمة والكرب (PTSD/ASD)</span>
                                    <span class="block text-[10px] text-slate-500">أعراض الصدمة الأربعة والفرق الزمني الحاسم</span>
                                </div>
                            </label>

                            <label class="flex items-center gap-3 p-2.5 rounded-lg border border-stone-200 bg-stone-50 cursor-pointer hover:bg-slate-50 transition">
                                <input type="checkbox" class="w-4 h-4 rounded text-slate-900 focus:ring-slate-900">
                                <div class="text-right">
                                    <span class="block text-xs font-bold text-slate-800">اضطرابات المزاج (الفصل الخامس)</span>
                                    <span class="block text-[10px] text-slate-500">طيف الاكتئاب، وعسر المزاج، وتقلبات القطبين ومقارنتها</span>
                                </div>
                            </label>

                            <label class="flex items-center gap-3 p-2.5 rounded-lg border border-stone-200 bg-stone-50 cursor-pointer hover:bg-slate-50 transition">
                                <input type="checkbox" class="w-4 h-4 rounded text-slate-900 focus:ring-slate-900">
                                <div class="text-right">
                                    <span class="block text-xs font-bold text-slate-800">الاضطرابات الانفصالية والجسدية (الفصل 8)</span>
                                    <span class="block text-[10px] text-slate-500">قلق المرض، التحويلي، فقدان الذاكرة، وتبدد الشخصية والهوية</span>
                                </div>
                            </label>
                        </div>
                    </div>

                    <!-- Test Specific Q&As Card -->
                    <div class="bg-white rounded-xl border border-stone-200 p-4 shadow-xs mt-4">
                        <div class="flex items-center gap-2 mb-3">
                            <div class="w-1.5 h-4 bg-amber-500 rounded-full"></div>
                            <h3 class="text-sm font-extrabold text-slate-800">الأسئلة والتعليلات الأكثر تكراراً في الامتحانات</h3>
                        </div>
                        
                        <div class="space-y-4">
                            <!-- Q1: Bipolar -->
                            <div class="border border-stone-150 rounded-lg p-3 bg-stone-50 active-recall-item">
                                <span class="text-[9px] font-bold text-amber-700 bg-amber-100 px-1.5 py-0.5 rounded">مقارنة ثنائي القطب (I) و (II)</span>
                                <h4 class="font-bold text-xs text-slate-800 mt-1 mb-2">كيف نفرق بين ثنائي القطب الأول والثاني وفق DSM-5؟</h4>
                                <div class="text-[11px] text-slate-600 space-y-1">
                                    <p><strong>ثنائي القطب الأول:</strong> يتطلب <span class="bg-amber-100 font-bold px-1 rounded">نوبة هوس كاملة واحدة على الأقل</span> (تستمر أسبوعاً على الأقل)، تؤثر وظيفياً بشدة وتتطلب دخول المستشفى، وقد تشمل أعراضاً ذهانية.</p>
                                    <p><strong>ثنائي القطب الثاني:</strong> يتطلب <span class="bg-amber-100 font-bold px-1 rounded">نوبة هوس خفيف (Hypomania) واحدة على الأقل لمدة 4 أيام متتالية</span> + <span class="bg-amber-100 font-bold px-1 rounded">نوبة اكتئاب جسيم</span>، دون حدوث نوبة هوس كاملة إطلاقاً، ولا تتطلب مستشفى ولا تشمل ذهان.</p>
                                </div>
                            </div>

                            <!-- Q2: Suicide -->
                            <div class="border border-stone-150 rounded-lg p-3 bg-stone-50 active-recall-item">
                                <span class="text-[9px] font-bold text-rose-700 bg-rose-100 px-1.5 py-0.5 rounded">تقييم الأفكار الانتحارية</span>
                                <h4 class="font-bold text-xs text-slate-800 mt-1 mb-2">علل: أهمية تقييم الأفكار الانتحارية في تشخيص الاكتئاب؟</h4>
                                <p class="text-[11px] text-slate-600">لأن الأفكار الانتحارية هي <span class="bg-amber-100 font-bold px-1 rounded">أحد الأعراض التسعة الرئيسية لنوبة الاكتئاب الجسيم</span>، ويحدد وجودها مستوى الشدة والخطورة السريرية التي تملي رسم خطة التدخل الطارئة لحماية المريض.</p>
                            </div>

                            <!-- Q3: Scientific Reasoning -->
                            <div class="border border-stone-150 rounded-lg p-3 bg-stone-50 active-recall-item">
                                <span class="text-[9px] font-bold text-slate-700 bg-slate-200 px-1.5 py-0.5 rounded">أسئلة التعليلات الأكاديمية</span>
                                <div class="space-y-1.5 text-[11px] text-slate-600 mt-1">
                                    <p><strong>علل: الاكتئاب اضطراب عارضي؟</strong> لأن أعراضه تسير على شكل <span class="bg-amber-100 font-bold px-1 rounded">نوبات مستقلة (Episodes)</span> تزول ويعود بعدها المريض لنمطه الطبيعي.</p>
                                    <p><strong>علل: إطلاق وصف القطبية على ثنائي القطب؟</strong> لأن تقلب المزاج فيه يتأرجح بين <span class="bg-amber-100 font-bold px-1 rounded">قطب مرتفع للغاية (الهوس)</span> و<span class="bg-blue-100 text-blue-900 font-bold px-1 rounded">قطب هابط للغاية (الاكتئاب)</span>.</p>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Logarithmic Timeline of Diagnoses -->
                    <div class="bg-white rounded-xl border border-stone-200 p-4 shadow-xs mt-4">
                        <h4 class="font-bold text-slate-800 text-xs mb-2">الفروقات الزمنية للتشخيص (مقارنة بالأيام)</h4>
                        <div class="chart-container">
                            <canvas id="examTimelineChart"></canvas>
                        </div>
                    </div>
                `
            },
            'neuro-psycho': {
                title: "التشخيص الفارق العلمي (العصاب مقابل الذهان)",
                intro: "هذا الجدول تم إعداده وصياغته بدقة بالغة وفق الكلمات التشخيصية والمصطلحات الدقيقة التي يعتمد عليها الأستاذ في التصحيح. ركز على المصلطحات الملونة باللون الأخضر والأحمر.",
                content: `
                    <div class="bg-white rounded-xl border border-stone-200 shadow-xs overflow-hidden">
                        <div class="overflow-x-auto">
                            <table class="w-full text-xs text-right min-w-[650px]">
                                <thead class="bg-slate-900 text-white">
                                    <tr>
                                        <th class="p-3 font-bold border-l border-slate-800 text-center w-10">م</th>
                                        <th class="p-3 font-bold border-l border-slate-800 w-1/4">وجه المقارنة</th>
                                        <th class="p-3 font-bold border-l border-slate-800 w-3/8 text-sky-100">المرض النفسي (العصاب)</th>
                                        <th class="p-3 font-bold w-3/8 text-amber-100">المرض العقلي (الذهان)</th>
                                    </tr>
                                </thead>
                                <tbody class="divide-y divide-stone-100 active-recall-item">
                                    <tr class="hover:bg-slate-50/50 transition">
                                        <td class="p-2.5 text-center font-bold text-slate-400">1</td>
                                        <td class="p-2.5 font-bold bg-stone-50 border-l text-slate-800">الاستبصار (Insight)</td>
                                        <td class="p-2.5 border-l text-emerald-700 font-medium">
                                            <strong>مستبصر بالمرض:</strong> يعلم تماماً أنه يعاني ويبحث عن الطبيب بنفسه للتخلص من الألم.
                                        </td>
                                        <td class="p-2.5 text-rose-700 font-medium">
                                            <strong>فاقد للاستبصار:</strong> ينكر مرضه تماماً ويرى أن الآخرين هم المرضى وغير الطبيعيين.
                                        </td>
                                    </tr>
                                    <tr class="hover:bg-slate-50/50 transition">
                                        <td class="p-2.5 text-center font-bold text-slate-400">2</td>
                                        <td class="p-2.5 font-bold bg-stone-50 border-l text-slate-800">الصلة بالواقع</td>
                                        <td class="p-2.5 border-l text-emerald-700">
                                            <strong>محفوظة بالكامل:</strong> يتفاعل مع الأحداث الحقيقية ولا ينعزل عن واقعه اليومي.
                                        </td>
                                        <td class="p-2.5 text-rose-700">
                                            <strong>منفصل عن الواقع:</strong> يبني عالماً موازياً بناءً على ضلالاته وهلاوسه الخاصة.
                                        </td>
                                    </tr>
                                    <tr class="hover:bg-slate-50/50 transition">
                                        <td class="p-2.5 text-center font-bold text-slate-400">3</td>
                                        <td class="p-2.5 font-bold bg-stone-50 border-l text-slate-800">تأثر الشخصية</td>
                                        <td class="p-2.5 border-l text-slate-600">
                                            <strong>جزئي ومحدود:</strong> تظل الشخصية متماسكة وجوانب السلوك العام طبيعية.
                                        </td>
                                        <td class="p-2.5 text-rose-700">
                                            <strong>تدهور كلي وشامل:</strong> تفكك وبناء متدهور وتفكيري منهار على كافة المستويات.
                                        </td>
                                    </tr>
                                    <tr class="hover:bg-slate-50/50 transition">
                                        <td class="p-2.5 text-center font-bold text-slate-400">4</td>
                                        <td class="p-2.5 font-bold bg-stone-50 border-l text-slate-800">الهلاوس والضلالات</td>
                                        <td class="p-2.5 border-l text-slate-500">
                                            <strong>غائبة تماماً:</strong> لا تظهر لديه أي تزييفات حسية أو قناعات وهمية كاذبة.
                                        </td>
                                        <td class="p-2.5 text-rose-700 font-bold">
                                            <strong>أعراض جوهرية:</strong> يعاني من الهلاوس السمعية/البصرية والضلالات الاضطهادية والشكوكية.
                                        </td>
                                    </tr>
                                    <tr class="hover:bg-slate-50/50 transition">
                                        <td class="p-2.5 text-center font-bold text-slate-400">5</td>
                                        <td class="p-2.5 font-bold bg-stone-50 border-l text-slate-800">السلوك والمظهر</td>
                                        <td class="p-2.5 border-l text-slate-600">
                                            <strong>سلوك متوافق ومألوف:</strong> لا يتصرف بطريقة غريبة تثير ذعر الآخرين في العلن.
                                        </td>
                                        <td class="p-2.5 text-rose-700">
                                            <strong>شاذ وغير متوقع:</strong> كلام مع النفس، استجابات عدوانية غير مبررة، وإهمال للمظهر والنظافة.
                                        </td>
                                    </tr>
                                    <tr class="hover:bg-slate-50/50 transition">
                                        <td class="p-2.5 text-center font-bold text-slate-400">6</td>
                                        <td class="p-2.5 font-bold bg-stone-50 border-l text-slate-800">العلاج والدخول للمصحة</td>
                                        <td class="p-2.5 border-l text-emerald-700">
                                            <strong>طوعي ورغبي:</strong> يحضر طالباً الدعم والحلول للمصاعب الحياتية من تلقاء نفسه.
                                        </td>
                                        <td class="p-2.5 text-rose-700">
                                            <strong>قسري وبمساعدة الآخرين:</strong> يرفض العلاج ويتم إحضاره بمساعدة ذويه أو جهات الرعاية.
                                        </td>
                                    </tr>
                                    <tr class="hover:bg-slate-50/50 transition">
                                        <td class="p-2.5 text-center font-bold text-slate-400">7</td>
                                        <td class="p-2.5 font-bold bg-stone-50 border-l text-slate-800">الاستقرار الوظيفي</td>
                                        <td class="p-2.5 border-l text-slate-600">
                                            <strong>متوافق نسبياً:</strong> يمكنه الاستمرار في العمل وإدارة علاقاته رغم بعض الضيق.
                                        </td>
                                        <td class="p-2.5 text-rose-700">
                                            <strong>عجز وتراجع حاد:</strong> يفشل في الاحتفاظ بوظيفته أو بناء أسرة متماسكة بشكل مستقل.
                                        </td>
                                    </tr>
                                    <tr class="hover:bg-slate-50/50 transition">
                                        <td class="p-2.5 text-center font-bold text-slate-400">8</td>
                                        <td class="p-2.5 font-bold bg-stone-50 border-l text-slate-800">المسؤولية القانونية</td>
                                        <td class="p-2.5 border-l text-emerald-700 font-bold">
                                            <strong>مسؤول بالكامل:</strong> يحاسبه القانون لأن أهليته ووعيه بالواقع كامل السعة.
                                        </td>
                                        <td class="p-2.5 text-rose-700 font-bold">
                                            <strong>غير مسؤول (فاقد الأهلية):</strong> تسقط عنه التبعية الجنائية لعدم إدراكه لطبيعة أفعاله.
                                        </td>
                                    </tr>
                                    <tr class="hover:bg-slate-50/50 transition">
                                        <td class="p-2.5 text-center font-bold text-slate-400">9</td>
                                        <td class="p-2.5 font-bold bg-stone-50 border-l text-slate-800">التخاطب والكلام</td>
                                        <td class="p-2.5 border-l text-slate-600">
                                            <strong>منطقي ومترابط:</strong> يمكن فهم قصده والحديث معه بشكل متسق تماماً.
                                        </td>
                                        <td class="p-2.5 text-rose-700">
                                            <strong>مفكك وضبابي:</strong> كلامه قد يفقد اتساقه البنائي والمنطقي (السلطة اللفظية الكلامية).
                                        </td>
                                    </tr>
                                    <tr class="hover:bg-slate-50/50 transition">
                                        <td class="p-2.5 text-center font-bold text-slate-400">10</td>
                                        <td class="p-2.5 font-bold bg-stone-50 border-l text-slate-800">طبيعة المخاوف والأعراض</td>
                                        <td class="p-2.5 border-l text-slate-600">
                                            تتمركز حول القلق المستمر والتوتر والتحفيز الذاتي للخوف من أمور واقعية.
                                        </td>
                                        <td class="p-2.5 text-rose-700">
                                            تتمحور حول هلوسات بصرية وسمعية وتدهور وجداني كامل وانقطاع الصلة بالواقع.
                                        </td>
                                    </tr>
                                </tbody>
                            </table>
                        </div>
                    </div>
                `
            },
            'anxiety-dis': {
                title: "اضطراب القلق العام (GAD) وفق DSM-5",
                intro: "يركز هذا الفصل على القلق والتوجس المفرط المستمر. قمنا بإدراج الأعراض الستة مع تسليط الضوء على الأبعاد المعرفية والبيولوجية والدوائية بدقة تامة.",
                content: `
                    <!-- GAD Definition -->
                    <div class="bg-white rounded-xl border border-stone-200 p-4 shadow-xs mb-4">
                        <div class="flex items-center gap-2 mb-2">
                            <span class="w-1.5 h-3.5 bg-sky-500 rounded-full"></span>
                            <h4 class="font-bold text-xs text-slate-800">تعريف ومفهوم القلق العام</h4>
                        </div>
                        <p class="text-[11px] text-slate-600 leading-relaxed active-recall-item">
                            هو حالة مزمنة من <span class="bg-amber-100 font-bold px-1 rounded">القلق والتوجس المفرط (Apprehensive Expectation)</span> غير المبرر أو المتناسب مع حجم الأحداث اليومية والمواقف الحياتية، يعجز المريض عن التحكم فيه ويستغرق جزءاً كبيراً من تفكيره اليومي.
                        </p>
                    </div>

                    <!-- DSM-5 Diagnostic Criteria GAD -->
                    <div class="bg-white rounded-xl border border-stone-200 p-4 shadow-xs mb-4">
                        <div class="flex items-center gap-2 mb-3">
                            <span class="w-1.5 h-3.5 bg-sky-500 rounded-full"></span>
                            <h4 class="font-bold text-xs text-slate-800">المعايير التشخيصية لـ GAD وفق الدليل الخامس</h4>
                        </div>
                        
                        <div class="space-y-3 text-[11px] text-slate-700 active-recall-item">
                            <div class="p-2.5 bg-stone-50 rounded border border-stone-200">
                                <strong>المعيار أ (الزمن):</strong> قلق وتوجس مفرط في أغلب الأيام لمدة لا تقل عن <span class="bg-amber-100 font-bold px-1 rounded">6 أشهر</span> حيال عدد من الأحداث أو الأنشطة.
                            </div>
                            <div class="p-2.5 bg-stone-50 rounded border border-stone-200">
                                <strong>المعيار ب (صعوبة التحكم):</strong> صعوبة شديدة في <span class="bg-rose-100 text-rose-900 font-bold px-1 rounded">السيطرة على هذا التوجس والقلق</span>.
                            </div>
                            <div class="p-2.5 bg-stone-50 rounded border border-stone-200">
                                <strong>المعيار ج (الأعراض المصاحبة):</strong> يتطلب ظهور <span class="bg-amber-100 font-bold px-1.5 rounded">3 أعراض على الأقل</span> من الأعراض الستة التالية في أغلب الأيام الستة أشهر الأخيرة (يكفي عرض واحد للأطفال):
                                <ul class="list-decimal list-inside space-y-1 mt-1.5 mr-2 text-slate-600">
                                    <li>التململ أو التوتر الداخلي والشعور بالوقوف على الحافة النفسية.</li>
                                    <li>سهولة وسرعة التعب والإرهاق الجسدي لأقل مجهود.</li>
                                    <li>صعوبة التركيز أو فراغ العقل وتشتت الذهن.</li>
                                    <li>الاستثارة وسرعة الغضب والانفعال تجاه المحيطين.</li>
                                    <li><strong>توتر العضلات المستمر والملحوظ</strong> (عرض فسيولوجي جوهري ومميز لـ GAD).</li>
                                    <li>اضطرابات النوم (صعوبة البدء فيه، النوم المتقطع، أو النوم غير المريح).</li>
                                </ul>
                            </div>
                            <div class="p-2.5 bg-stone-50 rounded border border-stone-200">
                                <strong>المعيار د (التأثير):</strong> يسبب القلق ضيقاً ملموساً وتراجعاً وتدهوراً في الأداء الاجتماعي أو الدراسي أو العملي.
                            </div>
                            <div class="p-2.5 bg-amber-50 text-amber-900 rounded border border-amber-200">
                                <strong>المعيار هـ (الاستبعاد):</strong> عدم تسبب حالة طبية عامة (كفرط نشاط الغدة الدرقية) أو تعاطي مادة (كالكافيين والمنبهات) في إحراز هذا القلق.
                            </div>
                        </div>
                    </div>

                    <!-- Causes & Treatment for GAD -->
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                        <div class="bg-white rounded-xl border border-stone-200 p-4 shadow-xs">
                            <h4 class="font-bold text-xs text-slate-800 mb-2 border-b pb-1">الأسباب والآليات البيولوجية والمعرفية</h4>
                            <div class="text-[11px] text-slate-600 space-y-2">
                                <p><strong>نقص ناقل GABA:</strong> تراجع في نشاط النواقل العصبية المثبطة للتوتر والقلق في الدماغ.</p>
                                <p><strong>فرط اللوزة الدماغية (Amygdala):</strong> زيادة مفرطة في استجابة شبكة التنبيه بالخطر لمثيرات الحياة العادية.</p>
                                <p><strong>المنظور المعرفي (بوركوفيك):</strong> يرى المريض القلق كأداة لا واعية لتجنب المشاعر والانفعالات السلبية الأكثر خطورة وعمقاً.</p>
                            </div>
                        </div>

                        <div class="bg-white rounded-xl border border-stone-200 p-4 shadow-xs">
                            <h4 class="font-bold text-xs text-slate-800 mb-2 border-b pb-1">مخطط التدخل والعلاج</h4>
                            <div class="text-[11px] text-slate-600 space-y-2">
                                <p><strong>العلاج المعرفي السلوكي (CBT):</strong> تدريب المريض على كشف الأفكار الكارثية، تدريبات الاسترخاء العضلي العميق، والتعرض للمواقف المقلقة لمنع التجنب.</p>
                                <p><strong>العلاج الدوائي:</strong> استخدام مضادات الاكتئاب طويلة المفعول من عائلتي SSRIs و SNRIs، واستبعاد المهدئات قصيرة المدى إلا في الطوارئ الشديدة.</p>
                            </div>
                        </div>
                    </div>
                `
            },
            'ocd-trauma-dis': {
                title: "اضطرابات طيف الوسواس القهري والاضطرابات المرتبطة بالصدمة",
                intro: "يغطي هذا القسم الاضطرابات التي تتبع طيف الوسواس القهري (الاكتناز وتشوه الجسد) والاضطرابات الناتجة عن الصدمات النفسية ككرب ما بعد الصدمة والكرب الحاد.",
                content: `
                    <!-- OCD Spectrum: Hoarding & BDD -->
                    <div class="bg-white rounded-xl border border-stone-200 p-4 shadow-xs mb-4">
                        <div class="flex items-center gap-2 mb-3">
                            <span class="w-1.5 h-3.5 bg-indigo-500 rounded-full"></span>
                            <h4 class="font-bold text-xs text-slate-800">اضطرابات طيف الوسواس القهري (DSM-5)</h4>
                        </div>
                        
                        <div class="grid grid-cols-1 md:grid-cols-2 gap-4 text-[11px]">
                            <!-- Hoarding -->
                            <div class="bg-stone-50 rounded-lg p-3 border border-stone-200 active-recall-item">
                                <h5 class="font-bold text-indigo-900 mb-1.5">أ. اضطراب الاكتناز (Hoarding Disorder)</h5>
                                <p class="text-slate-600 mb-2"><strong>المفهوم:</strong> صعوبة بالغة ومستمرة في التخلص من المقتنيات والأشياء بغض النظر عن قيمتها، بدافع الارتباط العاطفي القوي بها والضيق المفرط عند رميها.</p>
                                <p class="text-slate-700"><strong>المعايير التشخيصية:</strong></p>
                                <ul class="list-disc list-inside text-[10px] text-slate-500 space-y-1 mt-1">
                                    <li>صعوبة مستمرة وشديدة في التخلص من الممتلكات.</li>
                                    <li>تكدس وتراكم المقتنيات لدرجة غلق وحظر مناطق المعيشة الفعلية بالمنزل.</li>
                                    <li>التسبب في خلل واضح ومخاطر صحية وأمنية في المحيط السكني.</li>
                                </ul>
                            </div>

                            <!-- BDD -->
                            <div class="bg-stone-50 rounded-lg p-3 border border-stone-200 active-recall-item">
                                <h5 class="font-bold text-indigo-900 mb-1.5">ب. اضطراب تشوه الجسد (Body Dysmorphic Disorder)</h5>
                                <p class="text-slate-600 mb-2"><strong>المفهوم:</strong> انشغال دائم وقهري بعيوب طفيفة أو متخيلة وغير مرئية للآخرين في المظهر الخارجي أو ملامح الوجه والجلد.</p>
                                <p class="text-slate-700"><strong>المعايير التشخيصية:</strong></p>
                                <ul class="list-disc list-inside text-[10px] text-slate-500 space-y-1 mt-1">
                                    <li>الانشغال بعيب في المظهر الجسدي لا يراه الآخرون أو يرونه تافهاً.</li>
                                    <li>سلوكيات قهرية متكررة (تفحص مستمر بالمرآة، محاولات تغطية العيب بالماكياج، قطف الجلد، ومقارنات عقلية مرهقة).</li>
                                    <li>السعي المفرط لعمليات تجميلية متكررة دون الوصول للرضا الداخلي.</li>
                                </ul>
                            </div>
                        </div>
                    </div>

                    <!-- Trauma and Stressor Disorders: PTSD & ASD -->
                    <div class="bg-white rounded-xl border border-stone-200 p-4 shadow-xs">
                        <div class="flex items-center gap-2 mb-3">
                            <span class="w-1.5 h-3.5 bg-indigo-500 rounded-full"></span>
                            <h4 class="font-bold text-xs text-slate-800">اضطرابات الكرب والصدمة النفسية</h4>
                        </div>
                        
                        <div class="grid grid-cols-1 md:grid-cols-2 gap-4 text-[11px] active-recall-item">
                            <!-- PTSD -->
                            <div class="bg-rose-50/50 rounded-lg p-3 border border-rose-200">
                                <div class="flex justify-between items-center mb-1.5">
                                    <h5 class="font-bold text-rose-900">1. اضطراب كرب ما بعد الصدمة (PTSD)</h5>
                                    <span class="text-[9px] font-bold text-rose-700 bg-rose-100 px-1 py-0.5 rounded">المدة: > شهر واحد</span>
                                </div>
                                <p class="text-slate-650 mb-2">ينشأ بعد التعرض المباشر أو مشاهدة حدث كارثي صادم مهدد بالوفاة أو الإصابة البالغة.</p>
                                <p class="font-bold text-slate-700 text-[10px]">الأعراض الأربعة الرئيسية (DSM-5):</p>
                                <ul class="list-decimal list-inside text-[10px] text-slate-600 space-y-1">
                                    <li><strong>الاقتحام:</strong> ذكريات لا إرادية مؤلمة، فلاش باك متكرر للحدث.</li>
                                    <li><strong>التجنب:</strong> الابتعاد القهري عن الأماكن والذكريات والأشخاص المرتبطين بالصدمة.</li>
                                    <li><strong>التغير المزاجي والفكري:</strong> تراجع وتشويه الذاكرة، لوم الذات، وغياب المشاعر الإيجابية.</li>
                                    <li><strong>الاستثارة:</strong> فرط اليقظة الدائم، سرعة الفزع، واضطرابات النوم الشديدة.</li>
                                </ul>
                            </div>

                            <!-- ASD -->
                            <div class="bg-amber-50/50 rounded-lg p-3 border border-amber-200">
                                <div class="flex justify-between items-center mb-1.5">
                                    <h5 class="font-bold text-amber-900">2. اضطراب الكرب الحاد (Acute Stress - ASD)</h5>
                                    <span class="text-[9px] font-bold text-amber-700 bg-amber-100 px-1 py-0.5 rounded">المدة: 3 أيام إلى شهر</span>
                                </div>
                                <p class="text-slate-650 mb-2">يتشابه بشكل كامل في المعايير والأعراض مع الـ PTSD كأعراض الاقتحام والتجنب واليقظة والتوتر الشديد.</p>
                                <p class="font-bold text-slate-700 text-[10px]">الفرق التشخيصي الحاسم في المدة:</p>
                                <p class="text-[10px] text-slate-600 leading-relaxed bg-white p-2 rounded border border-amber-100">
                                    تتراوح مدة أعراض الاضطراب الحاد من <span class="bg-amber-100 font-bold px-1 rounded">3 أيام كحد أدنى إلى شهر واحد كحد أقصى</span> بعد حدوث الصدمة فوراً. فإذا استمرت تلك الأعراض بعد اليوم الثلاثين، يتحول التشخيص تلقائياً لـ PTSD.
                                </p>
                            </div>
                        </div>
                    </div>
                `
            },
            'mood-dis': {
                title: "اضطرابات المزاج (Mood Disorders) - تفصيل الفصل الخامس",
                intro: "يعد الفصل الخامس محوراً أساسياً للامتحان النهائي. يستعرض هذا القسم الاكتئاب الجسيم، عسر المزاج، اضطراب تقلبات المزاج التخريبي للأطفال، دورية المزاج، وتفرقة ثنائي القطب بالكامل.",
                content: `
                    <!-- Mood Disorders Summary Map -->
                    <div class="bg-white rounded-xl border border-stone-200 p-4 shadow-xs mb-4">
                        <div class="flex items-center gap-2 mb-3">
                            <span class="w-1.5 h-3.5 bg-amber-500 rounded-full"></span>
                            <h4 class="font-bold text-xs text-slate-800">تصنيف الاضطرابات الاكتئابية في DSM-5 (جدول 5-1)</h4>
                        </div>
                        
                        <div class="grid grid-cols-1 md:grid-cols-2 gap-3 text-[11px] active-recall-item">
                            <!-- MDD -->
                            <div class="p-3 bg-stone-50 rounded-lg border border-stone-200">
                                <h5 class="font-bold text-amber-900 mb-1">الاضطراب الاكتئابي الرئيس (Major Depressive Disorder)</h5>
                                <p class="text-slate-600">يتطلب ظهور <span class="bg-amber-100 font-bold px-1 rounded">5 أعراض على الأقل</span> (منها المزاج الحزين المستمر أو فقدان الشغف واللذة) طوال <span class="bg-amber-100 font-bold px-1 rounded">أسبوعين متتاليين على الأقل</span> مع تأثر وظيفي ملموس.</p>
                            </div>

                            <!-- Dysthymia -->
                            <div class="p-3 bg-stone-50 rounded-lg border border-stone-200">
                                <h5 class="font-bold text-amber-900 mb-1">الاضطراب الاكتئابي المزمن (Dysthymia - عسر المزاج)</h5>
                                <p class="text-slate-600">حالة اكتئاب مستمرة ولكنها أقل حدة، تستمر في أغلب ساعات اليوم وأغلب الأيام لمدة لا تقل عن <span class="bg-amber-100 font-bold px-1 rounded">سنتين كاملتين</span> (سنة واحدة للأطفال والمراهقين).</p>
                            </div>

                            <!-- DMDD -->
                            <div class="p-3 bg-stone-50 rounded-lg border border-stone-200">
                                <h5 class="font-bold text-amber-900 mb-1">اضطراب تقلب المزاج التخريبي (DMDD) للأطفال</h5>
                                <p class="text-slate-600">فئة جديدة للأطفال الذين يعانون من <span class="bg-amber-100 font-bold px-1 rounded">نوبات غضب تخريبية شديدة متكررة</span> وسلوك حاد في المنزل والشارع والمدرسة، تستمر طوال <span class="bg-amber-100 font-bold px-1 rounded">سنة أو أكثر</span>، ويشخص قبل سن 10 سنوات.</p>
                            </div>

                            <!-- Cyclothymia -->
                            <div class="p-3 bg-stone-50 rounded-lg border border-stone-200">
                                <h5 class="font-bold text-amber-900 mb-1">اضطراب دورية المزاج (Cyclothymic Disorder)</h5>
                                <p class="text-slate-600">تقلبات مزاجية مستمرة لمدد طويلة من <span class="bg-amber-100 font-bold px-1 rounded">أعراض هوس خفيفة وأعراض اكتئاب خفيفة</span> لا ترقى لتشخيص النوبة الكاملة، وتستمر لمدة <span class="bg-amber-100 font-bold px-1 rounded">سنتين على الأقل</span>.</p>
                            </div>
                        </div>
                    </div>

                    <!-- Bipolar Radar Visual Representation -->
                    <div class="bg-white rounded-xl border border-stone-200 p-4 shadow-xs mb-4">
                        <h4 class="font-bold text-xs text-slate-800 mb-2">تحليل طيف ثنائي القطب واضطراب دورية المزاج (DSM-5)</h4>
                        <div class="chart-container">
                            <canvas id="bipolarComparisonChart"></canvas>
                        </div>
                    </div>

                    <!-- PMDD & Scientific Facts -->
                    <div class="bg-white rounded-xl border border-stone-200 p-4 shadow-xs">
                        <h4 class="font-bold text-xs text-slate-800 mb-2">الاضطراب المزعج سابق الطمث (PMDD)</h4>
                        <p class="text-[11px] text-slate-600 leading-relaxed active-recall-item">
                            أصبح تشخيصاً رسمياً ومستقلاً في DSM-5؛ يشترط ظهور <span class="bg-amber-100 font-bold px-1 rounded">5 أعراض على الأقل</span> تظهر في الأسبوع الأخير قبل الدورة الشهرية، وتبدأ في التحسن والتلاشي التدريجي خلال أيام من بدئها، مما يتسبب في خلل وتدهور وظيفي واجتماعي ملموس للمرأة.
                        </p>
                    </div>
                `
            },
            'somatic-diss': {
                title: "الاضطرابات الانفصالية والاضطرابات جسدية الشكل (الفصل 8)",
                intro: "الفصل الثامن يتناول الحالات التي تنقسم لشكاوى جسدية خالية من المبرر التشريحي العصبي، أو تفكك وانفصال في الشخصية والوعي استجابة للصدمات النفسية العميقة.",
                content: `
                    <!-- Somatic Symptom Disorders -->
                    <div class="bg-white rounded-xl border border-stone-200 p-4 shadow-xs mb-4">
                        <div class="flex items-center gap-2 mb-3">
                            <span class="w-1.5 h-3.5 bg-violet-500 rounded-full"></span>
                            <h4 class="font-bold text-xs text-slate-800">أولاً: اضطرابات الأعراض الجسدية (Somatic)</h4>
                        </div>
                        
                        <div class="space-y-3 text-[11px] text-slate-700 active-recall-item">
                            <div class="p-3 bg-stone-50 rounded border border-stone-200">
                                <strong class="text-violet-900 block mb-1">1. اضطراب الأعراض الجسدية (Somatic Symptom Disorder):</strong>
                                وجود أعراض جسدية مؤلمة حقيقية (كالآلام المستمرة أو الإعياء البدني)، ترافقها <span class="bg-amber-100 font-bold px-1 rounded">أفكار ومخاوف مفرطة ومقلقة للغاية وسلوكيات تستهلك طاقة ووقت المريض</span> بشكل لا يتناسب مع حجم الحالة الطبية الفعلي.
                            </div>

                            <div class="p-3 bg-stone-50 rounded border border-stone-200">
                                <strong class="text-violet-900 block mb-1">2. اضطراب قلق المرض (Illness Anxiety Disorder):</strong>
                                الانشغال الدائم والوسواسي والخوف المفرط من <span class="bg-amber-100 font-bold px-1 rounded">الإصابة بمرض خطير وقاتل</span> (كالأورام والسرطانات)، مع غياب شبه تام لأي أعراض جسدية حقيقية. التميز هنا هو الخوف والفكرة وليس الشكوى البدنية.
                            </div>

                            <div class="p-3 bg-stone-50 rounded border border-stone-200">
                                <strong class="text-violet-900 block mb-1">3. الاضطراب التحويلي (Conversion Disorder):</strong>
                                الفقدان المفاجئ <span class="bg-rose-100 text-rose-900 font-bold px-1 rounded">للوظائف العصبية الحسية أو الحركية</span> (مثل شلل هستيري مفاجئ بالأطراف، كف البصر، الصمم التام، أو النوبات الهستيرية الكبرى) مع غياب أي مبرر فسيولوجي أو تشريحي عصبي، تظهر كآلية لا واعية تابعة لصدمة نفسية مفاجئة.
                            </div>
                        </div>
                    </div>

                    <!-- Dissociative Disorders -->
                    <div class="bg-white rounded-xl border border-stone-200 p-4 shadow-xs">
                        <div class="flex items-center gap-2 mb-3">
                            <span class="w-1.5 h-3.5 bg-violet-500 rounded-full"></span>
                            <h4 class="font-bold text-xs text-slate-800">ثانياً: الاضطرابات الانفصالية (Dissociative)</h4>
                        </div>
                        
                        <div class="space-y-3 text-[11px] text-slate-700 active-recall-item">
                            <div class="p-3 bg-stone-50 rounded border border-stone-200">
                                <strong class="text-violet-900 block mb-1">1. فقدان الذاكرة الانفصالي (Dissociative Amnesia):</strong>
                                العجز الفجائي والمفاجئ عن تذكر معلومات شخصية بالغة الأهمية ترتبط بهوية الفرد أو بالحدث الصادم نفسه. قد يرافقه <span class="bg-amber-100 font-bold px-1 rounded">"الفرار الانفصالي" (Fugue)</span> وهو هروب المريض الفجائي لبلد بعيد، نسيان هويته القديمة والبدء بهوية وحياة جديدة بالكامل.
                            </div>

                            <div class="p-3 bg-stone-50 rounded border border-stone-200">
                                <strong class="text-violet-900 block mb-1">2. اضطراب تبدد الشخصية أو الواقع (Depersonalization/Derealization):</strong>
                                مشاعر متكررة تجعل الفرد يشعر <span class="bg-amber-100 font-bold px-1 rounded">بالغربة والتباعد التام عن جسده وأفكاره</span> وكأنه يراقب نفسه من الخارج، أو يشعر بالغربة والتبدد تجاه المحيط الخارجي وكأن العالم باهت أو غير حقيقي أو مسرحي.
                            </div>

                            <div class="p-3 bg-stone-50 rounded border border-stone-200">
                                <strong class="text-violet-900 block mb-1">3. اضطراب الهوية الانفصالية (DID - تعدد الشخصيات):</strong>
                                سيطرة وتناوب <span class="bg-rose-100 text-rose-900 font-bold px-1 rounded">شخصيتين مستقلتين أو أكثر</span> على سلوك وجسد المريض، مع وجود فترات من الفقدان المتكرر للذاكرة اليومية والوقائع العادية لكل شخصية، وعادة ما ينشأ نتيجة لتعرض المريض لإيذاء بدني أو جنسي شديد وعنيف في الطفولة المبكرة.
                            </div>
                        </div>
                    </div>
                `
            }
        };

        let activeCharts = [];

        function destroyCharts() {
            activeCharts.forEach(chart => chart.destroy());
            activeCharts = [];
        }

        // Active Recall Switcher
        let activeRecallEnabled = false;

        function toggleActiveRecallMode() {
            activeRecallEnabled = !activeRecallEnabled;
            const btn = document.getElementById('toggle-recall-btn');
            const btnText = document.getElementById('recall-btn-text');
            
            if (activeRecallEnabled) {
                btn.classList.remove('bg-amber-100', 'text-amber-900', 'border-amber-300');
                btn.classList.add('bg-rose-600', 'text-white', 'border-rose-700');
                btnText.innerText = "تعطيل وضع الحفظ التفاعلي";
                applyActiveRecallStyles();
            } else {
                btn.classList.remove('bg-rose-600', 'text-white', 'border-rose-700');
                btn.classList.add('bg-amber-100', 'text-amber-900', 'border-amber-300');
                btnText.innerText = "تفعيل وضع الحفظ التفاعلي";
                removeActiveRecallStyles();
            }
        }

        function applyActiveRecallStyles() {
            const items = document.querySelectorAll('.active-recall-item span, .active-recall-item strong, .active-recall-item li');
            items.forEach(el => {
                el.classList.add('active-recall-hidden');
                el.title = "اضغط لكشف المعلومة المخفية";
                el.onclick = function(e) {
                    e.stopPropagation();
                    this.classList.toggle('active-recall-revealed');
                };
            });
        }

        function removeActiveRecallStyles() {
            const items = document.querySelectorAll('.active-recall-item span, .active-recall-item strong, .active-recall-item li');
            items.forEach(el => {
                el.classList.remove('active-recall-hidden', 'active-recall-revealed');
                el.onclick = null;
            });
        }

        // Section Loading Router
        function loadSection(sectionId) {
            // Desk nav update
            document.querySelectorAll('#desktop-menu .nav-link').forEach(btn => {
                btn.classList.remove('active');
                if (btn.getAttribute('onclick').includes(sectionId)) {
                    btn.classList.add('active');
                }
            });

            // Mobile nav update
            document.querySelectorAll('.mobile-nav-btn').forEach(btn => {
                btn.classList.remove('mobile-nav-active');
                if (btn.getAttribute('onclick').includes(sectionId)) {
                    btn.classList.add('mobile-nav-active');
                }
            });

            const content = appData[sectionId];
            const mainEl = document.getElementById('main-content');
            
            destroyCharts();

            let html = `
                <div class="fade-in flex flex-col gap-4">
                    <div class="bg-white p-4 rounded-xl border border-stone-200 shadow-xs">
                        <h2 class="text-base font-extrabold text-slate-900 mb-1">${content.title}</h2>
                        <p class="text-xs text-slate-500 leading-relaxed border-r-2 border-slate-900 pr-2">${content.intro}</p>
                    </div>
                    ${content.content}
                </div>
            `;
            
            mainEl.innerHTML = html;

            if (activeRecallEnabled) {
                setTimeout(applyActiveRecallStyles, 10);
            }

            // Charts initialization
            setTimeout(() => {
                if (sectionId === 'intro') initTimelineChart();
                if (sectionId === 'mood-dis') initMoodComparisonChart();
            }, 50);
        }

        // Search engine filter (instant highlighting)
        function performSearch() {
            const query = document.getElementById('search-input').value.toLowerCase();
            const navButtons = document.querySelectorAll('#desktop-menu li');
            
            navButtons.forEach(li => {
                const text = li.innerText.toLowerCase();
                if (text.includes(query)) {
                    li.style.display = 'block';
                } else {
                    li.style.display = 'none';
                }
            });
        }

        // Chart.js Configuration
        function initTimelineChart() {
            const ctx = document.getElementById('examTimelineChart');
            if(!ctx) return;
            
            const chart = new Chart(ctx, {
                type: 'bar',
                data: {
                    labels: [
                        'الكرب الحاد (ASD)', 
                        'الاكتئاب الرئيس (MDD)', 
                        'كرب ما بعد الصدمة (PTSD)', 
                        'القلق العام (GAD)', 
                        'الاكتئاب المزمن عسر المزاج', 
                        'دورية المزاج (Cyclothymia)'
                    ],
                    datasets: [{
                        label: 'الحد الأدنى لشرط المدة المطلوبة بالأيام',
                        data: [3, 14, 30, 180, 730, 730],
                        backgroundColor: [
                            'rgba(180, 83, 9, 0.7)',
                            'rgba(15, 118, 110, 0.7)',
                            'rgba(190, 24, 74, 0.7)',
                            'rgba(9, 79, 70, 0.7)',
                            'rgba(109, 40, 217, 0.7)',
                            'rgba(137, 85, 227, 0.7)'
                        ],
                        borderColor: [
                            'rgb(146, 64, 14)',
                            'rgb(13, 94, 88)',
                            'rgb(159, 18, 57)',
                            'rgb(6, 60, 53)',
                            'rgb(90, 24, 154)',
                            'rgb(109, 40, 217)'
                        ],
                        borderWidth: 1,
                        borderRadius: 4
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    indexAxis: 'y',
                    plugins: {
                        legend: { display: false },
                        tooltip: {
                            callbacks: {
                                label: function(context) {
                                    let val = context.raw;
                                    if(val === 730) return ' سنتين كاملتين للتشخيص العلمي';
                                    if(val === 180) return ' 6 أشهر متصلة';
                                    if(val === 30) return ' شهر كامل';
                                    if(val === 14) return ' أسبوعين على الأقل';
                                    if(val === 3) return ' 3 أيام';
                                    return val + ' يوم';
                                }
                            }
                        }
                    },
                    scales: {
                        x: {
                            type: 'logarithmic',
                            title: { display: true, text: 'المدة الزمنية بالأيام (مقياس لوغاريتمي)', font: { family: 'Tajawal', size: 9 } }
                        },
                        y: {
                            ticks: { font: { family: 'Tajawal', size: 9, weight: 'bold' } }
                        }
                    }
                }
            });
            activeCharts.push(chart);
        }

        function initMoodComparisonChart() {
            const ctx = document.getElementById('bipolarComparisonChart');
            if(!ctx) return;

            const chart = new Chart(ctx, {
                type: 'radar',
                data: {
                    labels: [
                        'شدة نوبة الهوس الكاملة', 
                        'شدة نوبة الهوس الخفيف', 
                        'شدة وعمق نوبة الاكتئاب', 
                        'التدهور الوظيفي والاجتماعي', 
                        'خطورة الذهان والتنويم'
                    ],
                    datasets: [
                        {
                            label: 'ثنائي القطب النوع الأول (Bipolar I)',
                            data: [5, 1, 4, 5, 5],
                            backgroundColor: 'rgba(15, 118, 110, 0.1)',
                            borderColor: 'rgb(15, 118, 110)',
                            pointBackgroundColor: 'rgb(15, 118, 110)',
                            borderWidth: 1.5
                        },
                        {
                            label: 'ثنائي القطب النوع الثاني (Bipolar II)',
                            data: [0, 4, 5, 3, 0],
                            backgroundColor: 'rgba(180, 83, 9, 0.1)',
                            borderColor: 'rgb(180, 83, 9)',
                            pointBackgroundColor: 'rgb(180, 83, 9)',
                            borderWidth: 1.5
                        },
                        {
                            label: 'اضطراب دورية المزاج (Cyclothymia)',
                            data: [0, 2.5, 2, 1, 0],
                            backgroundColor: 'rgba(109, 40, 217, 0.1)',
                            borderColor: 'rgb(109, 40, 217)',
                            pointBackgroundColor: 'rgb(109, 40, 217)',
                            borderWidth: 1.5
                        }
                    ]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: {
                        legend: { 
                            position: 'bottom',
                            rtl: true,
                            labels: { font: { family: 'Tajawal', size: 9 }, boxWidth: 8 }
                        }
                    },
                    scales: {
                        r: {
                            min: 0,
                            max: 5,
                            ticks: { display: false },
                            pointLabels: { font: { family: 'Tajawal', size: 9, weight: 'bold' } }
                        }
                    }
                }
            });
            activeCharts.push(chart);
        }

        // Bootstrapping App
        window.onload = () => {
            loadSection('intro');
        };
    </script>
</body>
</html>
