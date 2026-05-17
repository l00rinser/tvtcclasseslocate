<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>دليل القاعات الرقمي | الكلية التقنية</title>
    <!-- React & Tailwind -->
    <script src="https://unpkg.com/react@18/umd/react.production.min.js"></script>
    <script src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"></script>
    <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Tajawal:wght@400;500;700;900&display=swap" rel="stylesheet">
    
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>

    <style>
        body { font-family: 'Tajawal', sans-serif; overflow-x: hidden; }
        .animate-fade-in { animation: fadeIn 0.5s ease-out forwards; }
        @keyframes fadeIn { from { opacity: 0; transform: translateY(15px); } to { opacity: 1; transform: translateY(0); } }
        .custom-scrollbar::-webkit-scrollbar { width: 4px; }
        .custom-scrollbar::-webkit-scrollbar-thumb { background: #E2E8F0; border-radius: 10px; }
        .aspect-portrait { aspect-ratio: 9 / 16; }
    </style>
</head>
<body class="bg-[#F8FAFC]">
    <div id="root"></div>

    <script type="text/babel">
        const { useState, useEffect } = React;
        
        const Icon = ({ name, size = 24, className = "" }) => {
            useEffect(() => { if (window.lucide) window.lucide.createIcons(); }, [name]);
            return <i data-lucide={name} style={{ width: size, height: size }} className={className}></i>;
        };

        const App = () => {
            const [currentPage, setCurrentPage] = useState('home'); 
            const [currentSlide, setCurrentSlide] = useState(0);
            const [isMenuOpen, setIsMenuOpen] = useState(false);
            const [buildNum, setBuildNum] = useState('');
            const [roomNum, setRoomNum] = useState('');
            const [roomFloor, setRoomFloor] = useState('');
            const [showDropdown, setShowDropdown] = useState(false);

            // روابط الخرائط الدقيقة المعتمدة لجميع المباني
            const buildingMaps = {
                '1': 'https://maps.app.goo.gl/xUXfJe1KSyVgmQWKA?g_st=ic',
                '2': 'https://maps.app.goo.gl/2zDEpd1QfnQL5CFe7?g_st=ic',
                '3': 'https://maps.app.goo.gl/8guwmPJ7RxQaYQQ1A?g_st=ic',
                '4': 'https://maps.app.goo.gl/2ut3RpjLEHqG85kv5?g_st=ic',
                '5': 'https://maps.app.goo.gl/CrquenzuDCBPkwCn8?g_st=ic',
                '6': 'https://maps.app.goo.gl/kYJ3whXEGSjmzfUa8?g_st=ic',
                '7': 'https://maps.app.goo.gl/on7b4AnGrLLaDJvm9?g_st=ic',
                '8': 'https://maps.app.goo.gl/EeT7jr57MyKCCdv39?g_st=ic',
                '9': 'https://maps.app.goo.gl/CvtS85BtCZfX8mZA9?g_st=ic',
                '10': 'https://maps.app.goo.gl/6xYDkdKdt2uyA3a69?g_st=ic',
                '11': 'https://maps.app.goo.gl/1XP1Syavimty6iGaA?g_st=ic',
                '12': 'https://maps.app.goo.gl/BYTrT9HXvwKmkEPp8?g_st=ic',
                '48': 'https://maps.app.goo.gl/mRquCHgxvEJ9n2ac6?g_st=ic'
            };

            // مصفوفة الروابط المباشرة الكاملة
            const localRoomImages = {
                '1_102': 'https://i.imgur.com/qc8djgs.jpg',
                '1_103': 'https://i.imgur.com/4BKPPGd.jpg',
                '1_104': 'https://i.imgur.com/oH1Lopx.jpg',
                '1_105': 'https://i.imgur.com/xlIWSMp.jpg',
                '1_124': 'https://i.imgur.com/R10WQOS.jpg',
                '1_125': 'https://i.imgur.com/J5m7yUu.jpg',
                '1_126': 'https://i.imgur.com/UOunI34.jpg',
                '1_127': 'https://i.imgur.com/CKWo9za.jpg',
                '1_128': 'https://i.imgur.com/oTGE7eM.jpg',
                '2_السلامة والصحة المهنية': 'https://i.imgur.com/bQrMFX5.jpg',
                '2_226': 'https://i.imgur.com/QHxJdhe.jpg',
                '2_230': 'https://i.imgur.com/LcuTy8s.jpg',
                '3_301': 'https://i.imgur.com/lNlmXki.jpg',
                '3_302': 'https://i.imgur.com/YZSXT6y.jpg',
                '3_303': 'https://i.imgur.com/FDWgH9R.jpg',
                '3_304': 'https://i.imgur.com/6loIeYu.jpg',
                '3_305': 'https://i.imgur.com/sn6GA5w.jpg',
                '3_327': 'https://i.imgur.com/rM8qqPA.jpg',
                '3_330': 'https://i.imgur.com/cya8Hp8.jpg',
                '4_401': 'https://i.imgur.com/Be0PAOZ.jpg',
                '4_402': 'https://i.imgur.com/S1wH1uE.jpg',
                '4_403': 'https://i.imgur.com/KOQhaKQ.jpg',
                '4_404': 'https://i.imgur.com/odZUnZb.jpg',
                '4_405': 'https://i.imgur.com/shvXDAm.jpg',
                '4_427': 'https://i.imgur.com/WQkjjNM.jpg',
                '4_429': 'https://i.imgur.com/3mE0sql.jpg',
                '5_501': 'https://i.imgur.com/tMOvTFm.jpg',
                '5_502': 'https://i.imgur.com/sopUL7C.jpg',
                '5_503': 'https://i.imgur.com/cv1SDzv.jpg',
                '5_504': 'https://i.imgur.com/xfmaecX.jpg',
                '5_505': 'https://i.imgur.com/g2BELtP.jpg',
                '5_530': 'https://i.imgur.com/47xcYxr.jpg',
                '5_532': 'https://i.imgur.com/OhNstve.jpg',
                '6_601': 'https://i.imgur.com/N0rfl8X.jpg',
                '6_602': 'https://i.imgur.com/YufG56P.jpg',
                '6_603': 'https://i.imgur.com/D5Qrukr.jpg',
                '6_604': 'https://i.imgur.com/vBVqbeP.jpg',
                '6_605': 'https://i.imgur.com/OPD4BWY.jpg',
                '6_627': 'https://i.imgur.com/b2zYY2T.jpg',
                '6_628': 'https://i.imgur.com/9fPEVQm.jpg',
                '6_629': 'https://i.imgur.com/5R8l5Kf.jpg',
                '7_701 قرطاسية ذكرى': 'https://i.imgur.com/jIkt0Ds.jpg',
                '7_702': 'https://i.imgur.com/ZuVpfLb.jpg',
                '7_703': 'https://i.imgur.com/5KsYeO1.jpg',
                '7_704': 'https://i.imgur.com/A91ovaT.jpg',
                '7_705': 'https://i.imgur.com/zjBdOfi.jpg',
                '7_727': 'https://i.imgur.com/EpivkhA.jpg',
                '7_728': 'https://i.imgur.com/pNUpyfz.jpg',
                '7_729': 'https://i.imgur.com/yJ1WDyP.jpg',
                '7_730': 'https://i.imgur.com/HduVjcG.jpg',
                '8_801': 'https://i.imgur.com/tsnxo7P.jpg',
                '8_802': 'https://i.imgur.com/OxUxB18.jpg',
                '8_803': 'https://i.imgur.com/4nkUIHx.jpg',
                '8_804': 'https://i.imgur.com/oJLEeRE.jpg',
                '8_805': 'https://i.imgur.com/UOudTZR.jpg',
                '8_830': 'https://i.imgur.com/aQON4TP.jpg',
                '8_832': 'https://i.imgur.com/Qpsm2q4.jpg',
                '9_901': 'https://i.imgur.com/8wO40Av.jpg',
                '9_902': 'https://i.imgur.com/Ybdx79c.jpg',
                '9_903': 'https://i.imgur.com/k0Wca0S.jpg',
                '9_904': 'https://i.imgur.com/uRXUV1t.jpg',
                '9_905': 'https://i.imgur.com/f6WzDOG.jpg',
                '9_927': 'https://i.imgur.com/H4J7glG.jpg',
                '9_928': 'https://i.imgur.com/nIZIwgk.jpg',
                '9_929': 'https://i.imgur.com/Xo8WYAm.jpg',
                '10_التنسيق الوظيفي': 'https://i.imgur.com/An6ZA7y.jpg',
                '10_1027': 'https://i.imgur.com/v3psnuu.jpg',
                '10_1029': 'https://i.imgur.com/uA1g0K8.jpg',
                '11_1101': 'https://i.imgur.com/DkG7Tlx.jpg',
                '11_1102': 'https://i.imgur.com/a3RrfBi.jpg',
                '11_1103': 'https://i.imgur.com/ro3gtxt.jpg',
                '11_1104': 'https://i.imgur.com/796YRy1.jpg',
                '11_1105': 'https://i.imgur.com/nz8PQW8.jpg',
                '11_1127': 'https://i.imgur.com/6TKT8mw.jpg',
                '11_1129': 'https://i.imgur.com/GbbhkH7.jpg',
                '12_1201': 'https://i.imgur.com/LOmDJSg.jpg',
                '12_عمادة التدريب وشؤون المتدربين': 'https://i.imgur.com/f42uPUm.jpg',
                '12_1224': 'https://i.imgur.com/FHJz6Xf.jpg',
                '12_1225': 'https://i.imgur.com/ek7mf8W.jpg',
                '12_1226': 'https://i.imgur.com/BkmqLlm.jpg',
                '12_1227': 'https://i.imgur.com/aWzH7rH.jpg',
                '48_4801': 'https://i.imgur.com/3ZuUJNc.jpg',
                '48_4802': 'https://i.imgur.com/iLHROQg.jpg',
                '48_4804': 'https://i.imgur.com/Olu0uOc.jpg',
                '48_4805': 'https://i.imgur.com/XMwtxPB.jpg',
                '48_4806': 'https://i.imgur.com/fyrHiYn.jpg',
                '48_4807': 'https://i.imgur.com/zEtHoHR.jpg',
                '48_4808': 'https://i.imgur.com/9ESRTk6.jpg',
                '48_4809': 'https://i.imgur.com/0C08R0J.jpg',
                '48_4810': 'https://i.imgur.com/IXo4xqJ.jpg',
                '48_4821': 'https://i.imgur.com/SNBLUAw.jpg',
                '48_4822': 'https://i.imgur.com/a8KHT57.jpg',
                '48_4823': 'https://i.imgur.com/BEHynqM.jpg',
                '48_4824': 'https://i.imgur.com/soQtdjP.jpg',
                '48_4825': 'https://i.imgur.com/oELjx50.jpg',
                '48_4826': 'https://i.imgur.com/6RsWBQ2.jpg',
                '48_4827': 'https://i.imgur.com/eWxd6Ap.jpg',
                '48_4828': 'https://i.imgur.com/HpH6oTo.jpg',
                '48_4829': 'https://i.imgur.com/rwUtT4d.jpg',
                '48_4830': 'https://i.imgur.com/qwYe7x3.jpg',
                '48_4831': 'https://i.imgur.com/VYF2uxI.jpg',
                '48_4834': 'https://i.imgur.com/unIANzp.jpg',
                '48_4835': 'https://i.imgur.com/LamxMBh.jpg'
            };

            const roomsByBuilding = {
                '1': { 'الدور الأول': ['102', '103', '104', '105'], 'الدور الثاني': ['124', '125', '126', '127', '128'] },
                '2': { 'الدور الأول': ['السلامة والصحة المهنية'], 'الدور الثاني': ['226', '230'] },
                '3': { 'الدور الأول': ['301', '302', '303', '304', '305'], 'الدور الثاني': ['327', '330'] },
                '4': { 'الدور الأول': ['401', '402', '403', '404', '405'], 'الدور الثاني': ['427', '429'] },
                '5': { 'الدور الأول': ['501', '502', '503', '504', '505'], 'الدور الثاني': ['530', '532'] },
                '6': { 'الدور الأول': ['601', '602', '603', '604', '605'], 'الدور الثاني': ['627', '628', '629'] },
                '7': { 'الدور الأول': ['701 قرطاسية ذكرى', '702', '703', '704', '705'], 'الدور الثاني': ['727', '728', '729', '730'] },
                '8': { 'الدور الأول': ['801', '802', '803', '804', '805'], 'الدور الثاني': ['830', '831', '832'] },
                '9': { 'الدور الأول': ['901', '902', '903', '904', '905'], 'الدور الثاني': ['927', '928', '929'] },
                '10': { 'الدور الأول': ['التنسيق الوظيفي'], 'الدور الثاني': ['1027', '1029'] },
                '11': { 'الدور الأول': ['1101', '1102', '1103', '1104', '1105'], 'الدور الثاني': ['1129', '1127'] },
                '12': { 'الدور الأول': ['1201', 'عمادة التدريب وشؤون المتدربين'], 'الدور الثاني': ['1224', '1225', '1226', '1227'] },
                '48': { 
                    'الدور الأول': ['4801', '4802', '4804', '4805', '4806', '4807', '4808', '4809', '4810'],
                    'الدور الثاني': ['4821', '4822', '4823', '4824', '4825', '4826', '4827', '4828', '4829', '4830', '4831', '4834', '4835']
                }
            };

            const slides = [
                { title: "بسم الله الرحمٰن الرحيم", content: "هذا الدليل صمم ليسهل عليك الوصول لقاعتك الدراسية بكل يسر وسهولة. اتبع الخطوات التالية لمعرفة رقم قاعتك وكيفية الوصول إليها.", noImage: true },
                { title: "١- ادخل لموقع رايات", content: "توجه إلى البوابة الإلكترونية لخدمات المتدربين (رايات).", imgUrl: "https://i.imgur.com/BE5IqOv.jpeg" },
                { title: "٢- اضغط على جدول المتدرب", content: "من القائمة الرئيسية، اختر أيقونة عرض جدول المتدرب.", imgUrl: "https://i.imgur.com/JugluUq.jpeg" },
                { title: "٣- سجل الدخول", content: "استخدم الإيميل الجامعي الخاص بك وكلمة السر للدخول على بياناتك.", imgUrl: "https://i.imgur.com/QdGXep4.jpeg" },
                { title: "٤- اضغط على تفاصيل الجدول", content: "بعد ظهور الجدول، انقر على زر (تفاصيل الجدول) لتظهر لك معلومات الغرف.", imgUrl: "https://i.imgur.com/mR9D53m.jpeg" },
                { title: "٥- تحليل رقم القاعة والمبنى", content: "ركز على أول رقمين هما رقم المبنى، وآخر ٣ أرقام هي رقم القاعة.", infoBox: "مثال: 4801 تعني مبنى 48 وقاعة 01.", imgUrl: "https://i.imgur.com/yFuBA6s.jpeg", final: true }
            ];

            const Header = () => (
                <header className="fixed top-0 w-full h-20 bg-white/80 backdrop-blur-md shadow-sm flex items-center justify-center z-40 px-6 border-b border-slate-100">
                    <button onClick={() => setIsMenuOpen(true)} className="absolute right-6 p-2 text-green-800"><Icon name="menu" size={28} /></button>
                    <div className="font-black text-green-800 text-lg">دليل القاعات الرقمي</div>
                </header>
            );

            const Sidebar = () => (
                <div className={`fixed inset-0 z-50 transition-all ${isMenuOpen ? 'visible' : 'invisible'}`}>
                    <div className="absolute inset-0 bg-slate-900/20 backdrop-blur-sm" onClick={() => setIsMenuOpen(false)}></div>
                    <div className={`absolute top-0 right-0 h-full w-72 bg-white shadow-2xl transition-transform duration-300 ${isMenuOpen ? 'translate-x-0' : 'translate-x-full'} p-8`}>
                        <button onClick={() => setIsMenuOpen(false)} className="mb-10 text-slate-300 hover:text-red-500"><Icon name="x" size={32} /></button>
                        <nav className="space-y-4">
                            <div onClick={() => {setCurrentPage('home'); setCurrentSlide(0); setIsMenuOpen(false);}} className="flex items-center gap-4 p-4 rounded-2xl bg-green-50 text-green-700 font-bold cursor-pointer"><Icon name="home" /> الرئيسية</div>
                            <div onClick={() => {setCurrentPage('nav'); setIsMenuOpen(false);}} className="flex items-center gap-4 p-4 rounded-2xl text-slate-600 font-bold cursor-pointer hover:bg-slate-50"><Icon name="search" /> البحث عن قاعة</div>
                            <div onClick={() => {setCurrentPage('devs'); setIsMenuOpen(false);}} className="flex items-center gap-4 p-4 rounded-2xl text-slate-600 font-bold cursor-pointer hover:bg-slate-50"><Icon name="code" /> المطورين</div>
                        </nav>
                    </div>
                </div>
            );

            const HomeView = () => {
                const s = slides[currentSlide];
                return (
                    <div className="max-w-xl mx-auto mt-28 px-4 pb-12 animate-fade-in">
                        <div className="bg-white rounded-[45px] shadow-2xl shadow-slate-200/50 p-8 min-h-[700px] flex flex-col relative border border-white">
                            <div className="absolute top-0 left-0 right-0 h-1.5 flex gap-1 p-1">
                                {slides.map((_, i) => <div key={i} className={`flex-grow rounded-full ${i <= currentSlide ? 'bg-green-500' : 'bg-slate-100'}`} />)}
                            </div>
                            <div className="flex-grow flex flex-col justify-center">
                                <h1 className="text-3xl font-black text-slate-800 mb-6 text-center">{s.title}</h1>
                                <p className="text-slate-500 text-center text-lg leading-relaxed mb-8 px-4">{s.content}</p>
                                {s.infoBox && <div className="bg-green-50 p-4 rounded-2xl border border-green-100 text-green-800 text-xs font-bold mb-6 text-center">{s.infoBox}</div>}
                                {!s.noImage && s.imgUrl && (
                                    <div className="max-w-[300px] mx-auto w-full aspect-portrait bg-slate-50 rounded-[35px] border-2 border-dashed border-slate-200 overflow-hidden mb-8 shadow-inner">
                                        <img src={s.imgUrl} className="w-full h-full object-cover" alt="Step" />
                                    </div>
                                )}
                                {s.noImage && <div className="flex justify-center mb-8 text-green-600/20"><Icon name="sparkles" size={120} /></div>}
                            </div>
                            <div className="flex justify-between items-center mt-auto pt-6">
                                {currentSlide > 0 ? <button onClick={() => setCurrentSlide(p => p - 1)} className="w-14 h-14 bg-slate-100 rounded-full flex items-center justify-center text-slate-400"><Icon name="arrow-right" /></button> : <div className="w-14"/>}
                                {s.final ? <button onClick={() => setCurrentPage('nav')} className="bg-green-600 text-white px-10 py-4 rounded-2xl font-black shadow-lg">ابدأ البحث</button> : <button onClick={() => setCurrentSlide(p => p + 1)} className="w-14 h-14 bg-green-600 text-white rounded-full flex items-center justify-center shadow-lg"><Icon name="arrow-left" /></button>}
                            </div>
                        </div>
                    </div>
                );
            };

            const NavView = () => (
                <div className="max-w-md mx-auto mt-28 px-4 animate-fade-in pb-10">
                    <div className="bg-white rounded-[40px] p-8 shadow-xl">
                        <h2 className="text-xl font-black text-center mb-8">اختر المبنى والقاعة</h2>
                        <div className="space-y-4">
                            <div className="relative">
                                <button onClick={() => setShowDropdown(!showDropdown)} className="w-full p-5 bg-slate-50 border-2 border-slate-100 rounded-2xl font-black text-right flex justify-between items-center">
                                    <Icon name="chevron-down" className={showDropdown ? 'rotate-180' : ''} />
                                    <span>{buildNum ? `مبنى ${buildNum}` : 'اختر رقم المبنى'}</span>
                                </button>
                                {showDropdown && (
                                    <div className="absolute top-full left-0 right-0 mt-2 bg-white border rounded-2xl shadow-2xl z-20 max-h-60 overflow-y-auto p-2 custom-scrollbar">
                                        {Object.keys(roomsByBuilding).map(b => <div key={b} onClick={() => {setBuildNum(b); setShowDropdown(false);}} className="p-4 hover:bg-green-50 rounded-xl cursor-pointer font-bold text-right">مبنى {b}</div>)}
                                    </div>
                                )}
                            </div>
                            {buildNum && (
                                <div className="mt-6 animate-fade-in">
                                    <p className="text-[10px] font-black text-slate-400 mb-4 text-right">القاعات المتاحة بمبنى {buildNum}</p>
                                    <div className="max-h-[400px] overflow-y-auto pr-2 custom-scrollbar">
                                        {Object.entries(roomsByBuilding[buildNum] || {}).map(([floor, rooms]) => (
                                            <div key={floor} className="mb-6">
                                                <h4 className="text-[10px] font-bold text-green-600 mb-3 border-b pb-1">{floor}</h4>
                                                <div className="grid grid-cols-3 gap-2">
                                                    {rooms.map(r => (
                                                        <button key={r} onClick={() => {setRoomNum(r); setRoomFloor(floor); setCurrentPage('result');}} className="p-3 bg-white border border-slate-100 rounded-xl font-bold text-xs text-slate-700 hover:border-green-500 hover:text-green-600">
                                                            {r}
                                                        </button>
                                                    ))}
                                                </div>
                                            </div>
                                        ))}
                                    </div>
                                </div>
                            )}
                        </div>
                    </div>
                </div>
            );

            const ResultView = () => {
                const localKey = `${buildNum}_${roomNum}`;
                const doorImg = localRoomImages[localKey];
                const mapLink = buildingMaps[buildNum];

                return (
                    <div className="max-w-xl mx-auto mt-28 px-4 animate-fade-in pb-10">
                        <div className="bg-white rounded-[45px] overflow-hidden shadow-2xl border border-white">
                            <div className="p-8 text-center bg-green-50/50 border-b border-white">
                                <h3 className="text-3xl font-black text-slate-800">مبنى {buildNum}</h3>
                                <p className="text-green-600 font-bold text-lg">قاعة {roomNum}</p>
                                <div className="mt-2 text-slate-500 text-sm font-bold bg-white/50 inline-block px-4 py-1 rounded-full border border-slate-100">
                                    هذه القاعة تقع في {roomFloor}
                                </div>
                            </div>
                            
                            <div className="p-8">
                                <div className="max-w-[320px] mx-auto w-full aspect-portrait bg-slate-50 rounded-[40px] border-2 border-dashed border-slate-200 flex items-center justify-center overflow-hidden mb-8 shadow-inner">
                                    {doorImg ? (
                                        <img src={doorImg} className="w-full h-full object-cover" alt="Door" />
                                    ) : (
                                        <div className="text-slate-300 text-sm italic font-bold text-center p-10 flex flex-col items-center gap-4">
                                            <Icon name="smartphone" size={60} />
                                            <div>يرجى تصوير الباب بوضع "طولي"<br/>ليظهر هنا بشكل صحيح</div>
                                        </div>
                                    )}
                                </div>

                                <div className="space-y-3">
                                    {mapLink && (
                                        <a href={mapLink} target="_blank" rel="noopener noreferrer" className="w-full bg-green-600 text-white p-5 rounded-2xl font-black flex items-center justify-center gap-3 shadow-lg hover:bg-green-700 active:scale-95 transition-all">
                                            <Icon name="map-pin" /> موقع المبنى (خرائط قوقل)
                                        </a>
                                    )}
                                    <button onClick={() => setCurrentPage('nav')} className="w-full bg-slate-900 text-white p-5 rounded-2xl font-black flex items-center justify-center gap-3 shadow-lg hover:bg-slate-800 active:scale-95 transition-all">
                                        <Icon name="arrow-right" /> العودة للبحث
                                    </button>
                                </div>
                            </div>
                        </div>
                    </div>
                );
            };

            return (
                <div className="min-h-screen">
                    <Header /><Sidebar />
                    <main>
                        {currentPage === 'home' && <HomeView />}
                        {currentPage === 'nav' && <NavView />}
                        {currentPage === 'result' && <ResultView />}
                        {currentPage === 'devs' && (
                            <div className="max-w-md mx-auto mt-28 px-4 text-center animate-fade-in">
                                <div className="bg-white p-12 rounded-[50px] shadow-xl border border-white">
                                    <h2 className="text-2xl font-black text-green-800 mb-8 text-right">فريق التطوير</h2>
                                    <div className="space-y-6 text-right">
                                        <div className="bg-slate-50 p-6 rounded-3xl border border-slate-100">
                                            <p className="font-black text-xl text-slate-800">سعيد الزهراني</p>
                                            <span className="text-xs text-slate-400">المصمم والمطور</span>
                                        </div>
                                        <div className="bg-slate-50 p-6 rounded-3xl border border-slate-100">
                                            <p className="font-black text-xl text-slate-800">فراس اليزيدي</p>
                                            <span className="text-xs text-slate-400">مطور الأنظمة</span>
                                        </div>
                                    </div>
                                </div>
                            </div>
                        )}
                    </main>
                </div>
            );
        };

        const root = ReactDOM.createRoot(document.getElementById('root'));
        root.render(<App />);
    </script>
</body>
</html>
