<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ระบบแนะนำห้องเรียนตามความถนัด - โรงเรียนศรียาภัย</title>
    <meta name="description" content="ระบบวิเคราะห์และแนะนำห้องเรียนตามความถนัดและความสนใจของนักเรียน โรงเรียนศรียาภัย">
    
    <!-- ฟอนต์และไอคอน -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Sarabun:wght@300;400;600;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">

    <!-- ==========================================
         STYLE (CSS3 Modern Glassmorphism ธีมเหลือง-แดง)
         ========================================== -->
    <style>
        :root {
            --primary-red: #D32F2F;
            --primary-red-hover: #B71C1C;
            --primary-yellow: #FFD54F;
            --primary-yellow-dark: #FFC107;
            --light-accent: #FFF9C4;
            --bg-gradient: linear-gradient(135deg, #FFF5F5 0%, #FFFDE7 100%);
            --card-bg: rgba(255, 255, 255, 0.5);
            --card-border: rgba(255, 255, 255, 0.4);
            --card-shadow: rgba(183, 28, 28, 0.08);
            --text-color: #2c3e50;
            --text-muted: #607d8b;
            --header-bg: rgba(211, 47, 47, 0.12);
        }

        [data-theme="dark"] {
            --bg-gradient: linear-gradient(135deg, #120505 0%, #1a1600 100%);
            --card-bg: rgba(30, 20, 20, 0.7);
            --card-border: rgba(255, 213, 79, 0.15);
            --card-shadow: rgba(0, 0, 0, 0.5);
            --text-color: #eceff1;
            --text-muted: #b0bec5;
            --header-bg: rgba(20, 5, 5, 0.5);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Sarabun', sans-serif;
            transition: background-color 0.3s, border-color 0.3s, box-shadow 0.3s;
        }

        body {
            background: var(--bg-gradient);
            color: var(--text-color);
            min-height: 100vh;
            overflow-x: hidden;
            position: relative;
        }

        /* เอฟเฟกต์พื้นหลังวงกลมเบลอ */
        .bg-circles {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: -1;
            overflow: hidden;
        }
        .circle {
            position: absolute;
            border-radius: 50%;
            filter: blur(60px);
            opacity: 0.3;
            animation: floatAnimation 12s infinite ease-in-out;
        }
        .circle-1 { width: 400px; height: 400px; background: var(--primary-red); top: -10%; left: -10%; }
        .circle-2 { width: 450px; height: 450px; background: var(--primary-yellow); bottom: -10%; right: -10%; animation-delay: -3s; }
        @keyframes floatAnimation {
            0%, 100% { transform: translateY(0) scale(1); }
            50% { transform: translateY(-20px) scale(1.05); }
        }

        .glass-card {
            background: var(--card-bg);
            backdrop-filter: blur(14px);
            -webkit-backdrop-filter: blur(14px);
            border: 1px solid var(--card-border);
            border-radius: 16px;
            box-shadow: 0 8px 32px 0 var(--card-shadow);
        }

        /* Header Navigation */
        .main-header {
            background: var(--header-bg);
            backdrop-filter: blur(16px);
            -webkit-backdrop-filter: blur(16px);
            border-bottom: 1px solid var(--card-border);
            position: sticky;
            top: 0;
            z-index: 100;
        }
        .header-container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0.6rem 1.5rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 1rem;
        }
        .logo-area { display: flex; align-items: center; gap: 0.8rem; }
        
        /* สไตล์ของโลโก้โรงเรียนศรียาภัย */
        .sriyaphai-logo-img {
            width: 50px;
            height: 50px;
            object-fit: contain;
            border-radius: 50%;
            background-color: #ffffff;
            padding: 2px;
            box-shadow: 0 4px 10px rgba(183,28,28,0.2);
        }
        
        .brand-text h1 { font-size: 1.2rem; font-weight: 700; color: var(--primary-red); }
        [data-theme="dark"] .brand-text h1 { color: var(--primary-yellow); }
        .brand-text p { font-size: 0.8rem; color: var(--text-muted); }
        .main-nav { display: flex; gap: 0.3rem; flex-wrap: wrap; }
        .nav-btn {
            background: transparent;
            border: none;
            padding: 0.6rem 0.9rem;
            font-size: 0.9rem;
            color: var(--text-color);
            cursor: pointer;
            border-radius: 8px;
            font-weight: 600;
        }
        .nav-btn:hover, .nav-btn.active { background: var(--primary-red); color: white; }
        [data-theme="dark"] .nav-btn:hover, [data-theme="dark"] .nav-btn.active { background: var(--primary-yellow); color: #120505; }
        .theme-toggle-btn {
            background: var(--card-bg);
            border: 1px solid var(--card-border);
            width: 38px;
            height: 38px;
            border-radius: 50%;
            color: var(--text-color);
            cursor: pointer;
        }

        /* Layout */
        .content-container { max-width: 1200px; margin: 2rem auto; padding: 0 1.5rem; min-height: 70vh; }
        .app-section { display: none; animation: slideUpFade 0.4s forwards ease-out; }
        .active-section { display: block; }
        @keyframes slideUpFade {
            from { opacity: 0; transform: translateY(15px); }
            to { opacity: 1; transform: translateY(0); }
        }

        /* Components */
        .hero-card {
            background: var(--card-bg); backdrop-filter: blur(14px); -webkit-backdrop-filter: blur(14px);
            border: 1px solid var(--card-border); border-radius: 16px; box-shadow: 0 8px 32px var(--card-shadow);
            padding: 2.5rem; text-align: center; margin-bottom: 2rem;
        }
        .hero-card h2 { font-size: 1.8rem; color: var(--primary-red); margin-bottom: 0.8rem; }
        [data-theme="dark"] .hero-card h2 { color: var(--primary-yellow); }
        .hero-card p { margin-bottom: 1.5rem; color: var(--text-color); }
        
        .btn { padding: 0.65rem 1.3rem; border-radius: 8px; font-weight: 600; cursor: pointer; border: none; display: inline-flex; align-items: center; gap: 0.5rem; font-size: 0.9rem; }
        .btn-primary { background: var(--primary-red); color: white; }
        .btn-primary:hover { background: var(--primary-red-hover); }
        [data-theme="dark"] .btn-primary { background: var(--primary-yellow); color: #120505; }
        [data-theme="dark"] .btn-primary:hover { background: var(--primary-yellow-dark); }
        .btn-secondary { background: var(--card-bg); border: 1px solid var(--card-border); color: var(--text-color); }
        .hero-actions { display: flex; justify-content: center; gap: 0.8rem; flex-wrap: wrap; }

        .section-title-wrapper { margin: 2rem 0 1rem 0; border-left: 5px solid var(--primary-red); padding-left: 0.75rem; }
        [data-theme="dark"] .section-title-wrapper { border-left-color: var(--primary-yellow); }
        .level-group-title { font-size: 1.1rem; font-weight: bold; margin: 1.5rem 0 0.8rem 0; color: var(--text-muted); }

        .class-cards-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(250px, 1fr)); gap: 1.2rem; }
        .classroom-card {
            background: var(--card-bg); backdrop-filter: blur(14px); -webkit-backdrop-filter: blur(14px);
            border: 1px solid var(--card-border); border-radius: 16px; box-shadow: 0 8px 32px var(--card-shadow);
            padding: 1.5rem; cursor: pointer;
        }
        .classroom-card:hover { transform: translateY(-4px); box-shadow: 0 10px 25px rgba(213,47,47,0.15); }
        [data-theme="dark"] .classroom-card:hover { box-shadow: 0 10px 25px rgba(255,213,79,0.1); }
        .card-badge { background: var(--primary-yellow); color: #5d4037; padding: 0.15rem 0.4rem; border-radius: 4px; font-size: 0.75rem; font-weight: bold; display: inline-block; margin-bottom: 0.5rem; }
        [data-theme="dark"] .card-badge { background: var(--primary-red); color: white; }

        /* Quiz UI */
        .quiz-container-card {
            background: var(--card-bg); backdrop-filter: blur(14px); -webkit-backdrop-filter: blur(14px);
            border: 1px solid var(--card-border); border-radius: 16px; box-shadow: 0 8px 32px var(--card-shadow);
            padding: 2rem; max-width: 750px; margin: 0 auto;
        }
        .progress-bar-wrapper { width: 100%; background: rgba(0,0,0,0.08); height: 8px; border-radius: 4px; margin: 1rem 0; overflow: hidden; }
        .progress-bar-fill { height: 100%; background: linear-gradient(90deg, var(--primary-red) 0%, var(--primary-yellow) 100%); width: 0%; transition: width 0.3s; }
        .progress-status { text-align: right; font-size: 0.8rem; color: var(--text-muted); }
        .options-container { display: flex; flex-direction: column; gap: 0.7rem; margin-top: 1.2rem; }
        .option-choice-row {
            background: var(--card-bg); border: 1px solid var(--card-border); padding: 0.9rem; border-radius: 8px;
            cursor: pointer; display: flex; align-items: center; gap: 0.8rem;
        }
        .option-choice-row:hover, .option-choice-row.selected { background: var(--light-accent); border-color: var(--primary-yellow-dark); color: #2c3e50;}
        [data-theme="dark"] .option-choice-row:hover, [data-theme="dark"] .option-choice-row.selected { background: rgba(211,47,47,0.2
