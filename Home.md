
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>التحول الرقمي بين النضج المؤسسي وعبادة المؤشرات</title>
<link href="https://fonts.googleapis.com/css2?family=Amiri:ital,wght@0,400;0,700;1,400&family=Cairo:wght@300;400;600;700;900&display=swap" rel="stylesheet">
<style>
  :root {
    --ink: #0f1117;
    --cream: #f5f0e8;
    --gold: #c9a84c;
    --gold-light: #e8d08a;
    --red: #b03a2e;
    --teal: #1a5276;
    --teal-light: #2980b9;
    --gray: #6c757d;
    --light: #faf8f4;
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    background: var(--cream);
    color: var(--ink);
    font-family: 'Cairo', sans-serif;
    font-size: 17px;
    line-height: 1.9;
  }

  /* ═══════ COVER ═══════ */
  .cover {
    min-height: 100vh;
    background: var(--ink);
    position: relative;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    overflow: hidden;
    padding: 60px 40px;
  }

  .cover::before {
    content: '';
    position: absolute;
    inset: 0;
    background:
      radial-gradient(ellipse 80% 60% at 50% 110%, #1a3a5c88 0%, transparent 70%),
      radial-gradient(ellipse 60% 40% at 80% -10%, #c9a84c22 0%, transparent 60%);
  }

  .cover-grid {
    position: absolute;
    inset: 0;
    background-image:
      linear-gradient(rgba(201,168,76,0.07) 1px, transparent 1px),
      linear-gradient(90deg, rgba(201,168,76,0.07) 1px, transparent 1px);
    background-size: 50px 50px;
  }

  .cover-label {
    font-family: 'Cairo', sans-serif;
    font-size: 11px;
    font-weight: 600;
    letter-spacing: 4px;
    color: var(--gold);
    text-transform: uppercase;
    margin-bottom: 40px;
    position: relative;
    z-index: 1;
  }

  .cover h1 {
    font-family: 'Amiri', serif;
    font-size: clamp(2.2rem, 5vw, 3.8rem);
    color: #fff;
    text-align: center;
    line-height: 1.4;
    position: relative;
    z-index: 1;
    max-width: 800px;
  }

  .cover h1 span {
    color: var(--gold);
  }

  .cover-divider {
    width: 120px;
    height: 2px;
    background: linear-gradient(90deg, transparent, var(--gold), transparent);
    margin: 30px auto;
    position: relative;
    z-index: 1;
  }

  .cover-subtitle {
    font-family: 'Cairo', sans-serif;
    font-size: 1.05rem;
    color: rgba(255,255,255,0.65);
    text-align: center;
    max-width: 560px;
    position: relative;
    z-index: 1;
    font-weight: 300;
  }

  .cover-ornament {
    position: absolute;
    font-size: 280px;
    color: rgba(201,168,76,0.04);
    font-family: 'Amiri', serif;
    bottom: -40px;
    left: 50%;
    transform: translateX(-50%);
    user-select: none;
    z-index: 0;
    white-space: nowrap;
  }

  .cover-author {
    position: relative;
    z-index: 1;
    margin-top: 50px;
    display: flex;
    align-items: center;
    gap: 20px;
    background: rgba(255,255,255,0.05);
    border: 1px solid rgba(201,168,76,0.25);
    border-radius: 10px;
    padding: 20px 28px;
    max-width: 560px;
    animation-delay: 0.9s;
    opacity: 0;
  }

  .cover-author-avatar {
    width: 56px;
    height: 56px;
    border-radius: 50%;
    background: linear-gradient(135deg, var(--gold) 0%, #a07830 100%);
    display: flex;
    align-items: center;
    justify-content: center;
    font-family: 'Amiri', serif;
    font-size: 1.5rem;
    color: white;
    flex-shrink: 0;
    box-shadow: 0 4px 14px rgba(201,168,76,0.3);
  }

  .cover-author-info {
    text-align: right;
  }

  .cover-author-label {
    font-size: 0.75rem;
    color: var(--gold);
    letter-spacing: 2px;
    text-transform: uppercase;
    margin-bottom: 4px;
  }

  .cover-author-name {
    font-family: 'Amiri', serif;
    font-size: 1.15rem;
    color: white;
    margin-bottom: 4px;
  }

  .cover-author-bio {
    font-size: 0.82rem;
    color: rgba(255,255,255,0.55);
    line-height: 1.5;
  }

  .cover-scroll {
    position: absolute;
    bottom: 40px;
    left: 50%;
    transform: translateX(-50%);
    z-index: 2;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 8px;
    color: rgba(255,255,255,0.35);
    font-size: 11px;
    letter-spacing: 2px;
  }

  .cover-scroll::after {
    content: '';
    width: 1px;
    height: 40px;
    background: linear-gradient(to bottom, rgba(201,168,76,0.5), transparent);
  }

  /* ═══════ WRAPPER ═══════ */
  .wrapper {
    max-width: 900px;
    margin: 0 auto;
    padding: 0 30px;
  }

  /* ═══════ INTRO ═══════ */
  .intro-section {
    background: var(--light);
    padding: 80px 0 60px;
    border-bottom: 1px solid rgba(0,0,0,0.08);
  }

  .intro-section .wrapper {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 60px;
    align-items: center;
  }

  .intro-text p {
    font-size: 1.08rem;
    color: #333;
    margin-bottom: 20px;
  }

  .intro-text p:first-child {
    font-size: 1.2rem;
    font-weight: 600;
    color: var(--teal);
  }

  .intro-image {
    border-radius: 4px;
    overflow: hidden;
    position: relative;
  }

  .intro-image img {
    width: 100%;
    height: 280px;
    object-fit: cover;
    display: block;
    filter: grayscale(20%) contrast(1.05);
  }

  .intro-image::after {
    content: '';
    position: absolute;
    inset: 0;
    background: linear-gradient(135deg, rgba(26,82,118,0.35) 0%, transparent 60%);
  }

  /* ═══════ CHAPTER HEADERS ═══════ */
  .chapter {
    padding: 70px 0 40px;
  }

  .chapter-header {
    display: flex;
    align-items: flex-start;
    gap: 20px;
    margin-bottom: 40px;
  }

  .chapter-num {
    font-family: 'Amiri', serif;
    font-size: 4rem;
    color: var(--gold);
    line-height: 1;
    flex-shrink: 0;
    opacity: 0.6;
  }

  .chapter-title-block h2 {
    font-family: 'Amiri', serif;
    font-size: 1.9rem;
    color: var(--teal);
    line-height: 1.3;
    margin-bottom: 6px;
  }

  .chapter-title-block .ch-line {
    width: 50px;
    height: 3px;
    background: var(--gold);
    border-radius: 2px;
  }

  /* ═══════ COMPARISON BLOCK ═══════ */
  .compare-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 20px;
    margin: 40px 0;
  }

  .compare-card {
    border-radius: 6px;
    padding: 32px;
    position: relative;
    overflow: hidden;
  }

  .compare-card.good {
    background: linear-gradient(135deg, #1a5276 0%, #2980b9 100%);
    color: white;
  }

  .compare-card.bad {
    background: linear-gradient(135deg, #641e16 0%, #b03a2e 100%);
    color: white;
  }

  .compare-card h3 {
    font-family: 'Amiri', serif;
    font-size: 1.35rem;
    margin-bottom: 20px;
    display: flex;
    align-items: center;
    gap: 10px;
  }

  .compare-card h3 .icon {
    font-size: 1.5rem;
  }

  .compare-card ul {
    list-style: none;
  }

  .compare-card ul li {
    padding: 8px 0;
    border-bottom: 1px solid rgba(255,255,255,0.12);
    font-size: 0.95rem;
    display: flex;
    align-items: center;
    gap: 10px;
  }

  .compare-card ul li:last-child { border-bottom: none; }

  .compare-card ul li::before {
    content: '—';
    opacity: 0.5;
    flex-shrink: 0;
  }

  .compare-card .card-bg {
    position: absolute;
    bottom: -20px;
    left: -10px;
    font-size: 120px;
    opacity: 0.06;
    font-family: 'Amiri', serif;
  }

  /* ═══════ PULL QUOTE ═══════ */
  .pull-quote {
    border-right: 5px solid var(--gold);
    padding: 28px 32px;
    margin: 40px 0;
    background: rgba(201,168,76,0.06);
    border-radius: 0 6px 6px 0;
    position: relative;
  }

  .pull-quote p {
    font-family: 'Amiri', serif;
    font-size: 1.45rem;
    line-height: 1.7;
    color: var(--teal);
  }

  .pull-quote .attr {
    font-size: 0.85rem;
    color: var(--gray);
    margin-top: 10px;
    font-style: italic;
  }

  /* ═══════ MANIFESTATIONS ═══════ */
  .manifestation {
    background: white;
    border-radius: 8px;
    padding: 36px;
    margin-bottom: 24px;
    border: 1px solid rgba(0,0,0,0.07);
    position: relative;
    overflow: hidden;
    box-shadow: 0 2px 12px rgba(0,0,0,0.05);
  }

  .manifestation::before {
    content: '';
    position: absolute;
    top: 0;
    right: 0;
    width: 5px;
    height: 100%;
    background: var(--red);
  }

  .manifestation.m2::before { background: #8e44ad; }
  .manifestation.m3::before { background: #d35400; }
  .manifestation.m4::before { background: #16a085; }

  .manifestation h3 {
    font-family: 'Amiri', serif;
    font-size: 1.3rem;
    color: var(--ink);
    margin-bottom: 16px;
    display: flex;
    align-items: center;
    gap: 12px;
  }

  .manifestation h3 .mnum {
    background: var(--ink);
    color: white;
    width: 32px;
    height: 32px;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 0.85rem;
    font-family: 'Cairo', sans-serif;
    font-weight: 700;
    flex-shrink: 0;
  }

  .manifestation p {
    color: #444;
    line-height: 1.85;
    font-size: 1rem;
    margin-bottom: 14px;
  }

  .manifestation .result-box {
    background: rgba(176,58,46,0.07);
    border-radius: 4px;
    padding: 14px 18px;
    margin-top: 16px;
    border-right: 3px solid var(--red);
  }

  .manifestation.m2 .result-box { background: rgba(142,68,173,0.07); border-color: #8e44ad; }
  .manifestation.m3 .result-box { background: rgba(211,84,0,0.07); border-color: #d35400; }
  .manifestation.m4 .result-box { background: rgba(22,160,133,0.07); border-color: #16a085; }

  .manifestation .result-box strong {
    display: block;
    font-size: 0.82rem;
    letter-spacing: 1px;
    margin-bottom: 8px;
    opacity: 0.6;
    text-transform: uppercase;
  }

  .result-tags {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    margin-top: 6px;
  }

  .result-tags span {
    background: white;
    border: 1px solid rgba(0,0,0,0.12);
    padding: 4px 12px;
    border-radius: 20px;
    font-size: 0.83rem;
    color: #333;
  }

  /* ═══════ DARK SECTION ═══════ */
  .dark-section {
    background: var(--ink);
    color: white;
    padding: 70px 0;
    margin: 60px 0 0;
    position: relative;
    overflow: hidden;
  }

  .dark-section::before {
    content: '';
    position: absolute;
    inset: 0;
    background:
      radial-gradient(ellipse 70% 50% at 20% 50%, rgba(201,168,76,0.08) 0%, transparent 70%),
      radial-gradient(ellipse 60% 60% at 80% 50%, rgba(26,82,118,0.15) 0%, transparent 70%);
  }

  .dark-section .wrapper { position: relative; z-index: 1; }

  .dark-section h2 {
    font-family: 'Amiri', serif;
    font-size: 2rem;
    color: var(--gold);
    margin-bottom: 30px;
  }

  .dark-section p {
    color: rgba(255,255,255,0.75);
    margin-bottom: 16px;
    font-size: 1rem;
  }

  .escalation-box {
    background: rgba(255,255,255,0.05);
    border: 1px solid rgba(201,168,76,0.3);
    border-radius: 8px;
    padding: 30px;
    margin-top: 30px;
    display: flex;
    align-items: flex-start;
    gap: 20px;
  }

  .escalation-box .ebox-icon {
    font-size: 2.5rem;
    flex-shrink: 0;
    line-height: 1;
  }

  .escalation-box h4 {
    font-family: 'Amiri', serif;
    font-size: 1.3rem;
    color: var(--gold-light);
    margin-bottom: 10px;
  }

  .escalation-box p {
    color: rgba(255,255,255,0.65);
    font-size: 0.97rem;
    margin: 0;
  }

  /* ═══════ HEALTHY PILLARS ═══════ */
  .pillars-section {
    padding: 70px 0;
    background: var(--light);
  }

  .pillars-section h2 {
    font-family: 'Amiri', serif;
    font-size: 2rem;
    color: var(--teal);
    margin-bottom: 10px;
    text-align: center;
  }

  .pillars-section .sec-subtitle {
    text-align: center;
    color: var(--gray);
    margin-bottom: 50px;
    font-size: 0.97rem;
  }

  .pillars-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
  }

  .pillar {
    background: white;
    border-radius: 8px;
    padding: 28px 24px;
    border: 1px solid rgba(0,0,0,0.07);
    box-shadow: 0 2px 8px rgba(0,0,0,0.04);
    text-align: center;
    transition: transform 0.2s, box-shadow 0.2s;
  }

  .pillar:hover {
    transform: translateY(-3px);
    box-shadow: 0 8px 24px rgba(0,0,0,0.1);
  }

  .pillar .pillar-icon {
    font-size: 2.2rem;
    margin-bottom: 16px;
    display: block;
  }

  .pillar h4 {
    font-family: 'Amiri', serif;
    font-size: 1.1rem;
    color: var(--teal);
    margin-bottom: 10px;
  }

  .pillar p {
    font-size: 0.88rem;
    color: var(--gray);
    line-height: 1.7;
  }

  /* ═══════ CONCLUSION ═══════ */
  .conclusion {
    background: linear-gradient(135deg, var(--teal) 0%, #0f2d45 100%);
    color: white;
    padding: 80px 0;
    text-align: center;
    position: relative;
    overflow: hidden;
  }

  .conclusion::before {
    content: '';
    position: absolute;
    inset: 0;
    background-image:
      linear-gradient(rgba(255,255,255,0.03) 1px, transparent 1px),
      linear-gradient(90deg, rgba(255,255,255,0.03) 1px, transparent 1px);
    background-size: 40px 40px;
  }

  .conclusion .wrapper { position: relative; z-index: 1; }

  .conclusion h2 {
    font-family: 'Amiri', serif;
    font-size: 2.2rem;
    color: var(--gold-light);
    margin-bottom: 30px;
  }

  .conclusion p {
    color: rgba(255,255,255,0.8);
    max-width: 680px;
    margin: 0 auto 20px;
    font-size: 1.05rem;
  }

  .conclusion .final-quote {
    margin-top: 40px;
    background: rgba(201,168,76,0.12);
    border: 1px solid rgba(201,168,76,0.35);
    border-radius: 8px;
    padding: 32px;
    max-width: 680px;
    margin: 40px auto 0;
  }

  .conclusion .final-quote p {
    font-family: 'Amiri', serif;
    font-size: 1.35rem;
    color: var(--gold-light);
    line-height: 1.7;
    margin: 0;
  }

  /* ═══════ SECTION DIVIDER ═══════ */
  .section-divider {
    text-align: center;
    padding: 20px 0;
    color: var(--gold);
    font-size: 1.3rem;
    letter-spacing: 8px;
    opacity: 0.5;
  }

  /* ═══════ IMAGE BANDS ═══════ */
  .image-band {
    width: 100%;
    height: 220px;
    object-fit: cover;
    display: block;
    filter: grayscale(30%) contrast(1.1);
  }

  .image-band-wrapper {
    position: relative;
    overflow: hidden;
    margin: 40px 0;
    border-radius: 8px;
  }

  .image-band-wrapper::after {
    content: '';
    position: absolute;
    inset: 0;
    background: linear-gradient(to bottom, transparent 30%, rgba(15,17,23,0.6) 100%);
  }

  .image-band-caption {
    position: absolute;
    bottom: 20px;
    right: 24px;
    z-index: 2;
    color: rgba(255,255,255,0.8);
    font-size: 0.85rem;
    letter-spacing: 1px;
  }

  /* ═══════ BODY PROSE ═══════ */
  .prose {
    color: #333;
    font-size: 1.02rem;
    line-height: 1.95;
    margin-bottom: 20px;
  }

  .prose strong {
    color: var(--ink);
    font-weight: 700;
  }

  /* ═══════ INLINE STAT ═══════ */
  .stat-row {
    display: flex;
    gap: 20px;
    margin: 30px 0;
  }

  .stat-item {
    flex: 1;
    background: white;
    border-radius: 8px;
    padding: 24px;
    border: 1px solid rgba(0,0,0,0.08);
    text-align: center;
  }

  .stat-item .stat-num {
    font-family: 'Amiri', serif;
    font-size: 2.4rem;
    color: var(--teal);
    display: block;
    line-height: 1;
    margin-bottom: 6px;
  }

  .stat-item .stat-label {
    font-size: 0.88rem;
    color: var(--gray);
    line-height: 1.5;
  }

  /* ═══════ WARNING SIGNS ═══════ */
  .warning-section {
    background: #fdf6f0;
    padding: 70px 0;
    border-top: 1px solid rgba(0,0,0,0.07);
  }

  .warning-section h2 {
    font-family: 'Amiri', serif;
    font-size: 2rem;
    color: var(--red);
    margin-bottom: 8px;
  }

  .warning-section .sec-subtitle {
    color: var(--gray);
    font-size: 0.97rem;
    margin-bottom: 36px;
  }

  .warning-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 14px;
    margin-bottom: 36px;
  }

  .warning-item {
    background: white;
    border: 1px solid rgba(176,58,46,0.15);
    border-right: 4px solid var(--red);
    border-radius: 6px;
    padding: 16px 20px;
    display: flex;
    align-items: flex-start;
    gap: 12px;
    font-size: 0.95rem;
    color: #333;
  }

  .warning-item .wi {
    color: var(--red);
    font-size: 1.1rem;
    flex-shrink: 0;
    margin-top: 2px;
  }

  .diagnosis-box {
    background: linear-gradient(135deg, #641e16 0%, #b03a2e 100%);
    color: white;
    border-radius: 8px;
    padding: 28px 32px;
    text-align: center;
  }

  .diagnosis-box p {
    font-family: 'Amiri', serif;
    font-size: 1.3rem;
    line-height: 1.7;
  }

  .diagnosis-box strong {
    color: var(--gold-light);
  }

  /* ═══════ RESCUE SECTION ═══════ */
  .rescue-section {
    background: var(--light);
    padding: 70px 0;
  }

  .rescue-section h2 {
    font-family: 'Amiri', serif;
    font-size: 2rem;
    color: var(--teal);
    margin-bottom: 8px;
  }

  .rescue-section .sec-subtitle {
    color: var(--gray);
    font-size: 0.97rem;
    margin-bottom: 40px;
  }

  .rescue-step {
    background: white;
    border-radius: 8px;
    padding: 32px;
    margin-bottom: 20px;
    border: 1px solid rgba(0,0,0,0.07);
    box-shadow: 0 2px 10px rgba(0,0,0,0.04);
    display: grid;
    grid-template-columns: auto 1fr;
    gap: 24px;
    align-items: flex-start;
  }

  .rescue-step-num {
    width: 52px;
    height: 52px;
    background: linear-gradient(135deg, var(--teal), var(--teal-light));
    color: white;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-family: 'Amiri', serif;
    font-size: 1.4rem;
    flex-shrink: 0;
    box-shadow: 0 4px 12px rgba(26,82,118,0.3);
  }

  .rescue-step h4 {
    font-family: 'Amiri', serif;
    font-size: 1.2rem;
    color: var(--ink);
    margin-bottom: 10px;
  }

  .rescue-step p {
    color: #444;
    font-size: 0.97rem;
    line-height: 1.85;
  }

  .rescue-step .tip-box {
    background: rgba(26,82,118,0.06);
    border-right: 3px solid var(--teal);
    padding: 12px 16px;
    margin-top: 14px;
    border-radius: 0 4px 4px 0;
    font-size: 0.9rem;
    color: var(--teal);
    font-weight: 600;
  }

  /* ═══════ LEADERSHIP SECTION ═══════ */
  .leadership-section {
    background: var(--ink);
    padding: 70px 0;
    color: white;
    position: relative;
    overflow: hidden;
  }

  .leadership-section::before {
    content: '';
    position: absolute;
    inset: 0;
    background: radial-gradient(ellipse 80% 60% at 30% 50%, rgba(176,58,46,0.12) 0%, transparent 70%);
  }

  .leadership-section .wrapper { position: relative; z-index: 1; }

  .leadership-section h2 {
    font-family: 'Amiri', serif;
    font-size: 2rem;
    color: var(--gold);
    margin-bottom: 8px;
  }

  .leadership-section .sec-subtitle {
    color: rgba(255,255,255,0.55);
    font-size: 0.97rem;
    margin-bottom: 36px;
  }

  .leadership-traits {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 14px;
    margin-bottom: 36px;
  }

  .trait-item {
    background: rgba(255,255,255,0.05);
    border: 1px solid rgba(255,255,255,0.08);
    border-radius: 6px;
    padding: 14px 18px;
    font-size: 0.93rem;
    color: rgba(255,255,255,0.75);
    display: flex;
    align-items: center;
    gap: 10px;
  }

  .trait-item::before {
    content: '●';
    color: var(--red);
    font-size: 0.6rem;
    flex-shrink: 0;
  }

  .leadership-solutions {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 20px;
    margin-top: 30px;
  }

  .ls-card {
    background: rgba(255,255,255,0.04);
    border: 1px solid rgba(201,168,76,0.2);
    border-radius: 8px;
    padding: 28px;
  }

  .ls-card h4 {
    font-family: 'Amiri', serif;
    font-size: 1.1rem;
    color: var(--gold-light);
    margin-bottom: 12px;
    display: flex;
    align-items: center;
    gap: 10px;
  }

  .ls-card p {
    font-size: 0.9rem;
    color: rgba(255,255,255,0.65);
    line-height: 1.8;
  }

  .danger-quote {
    background: rgba(176,58,46,0.15);
    border: 1px solid rgba(176,58,46,0.4);
    border-radius: 8px;
    padding: 28px 32px;
    margin-top: 32px;
    text-align: center;
  }

  .danger-quote p {
    font-family: 'Amiri', serif;
    font-size: 1.3rem;
    color: #e8a090;
    line-height: 1.7;
  }

  /* ═══════ REFERENCES ═══════ */
  .references-section {
    background: #f0ede6;
    padding: 70px 0;
    border-top: 3px solid var(--gold);
  }

  .references-section h2 {
    font-family: 'Amiri', serif;
    font-size: 2rem;
    color: var(--ink);
    margin-bottom: 8px;
  }

  .references-section .sec-subtitle {
    color: var(--gray);
    font-size: 0.95rem;
    margin-bottom: 40px;
  }

  .ref-card {
    background: white;
    border-radius: 8px;
    padding: 28px;
    margin-bottom: 20px;
    border: 1px solid rgba(0,0,0,0.08);
    box-shadow: 0 2px 8px rgba(0,0,0,0.04);
    position: relative;
    overflow: hidden;
  }

  .ref-card::before {
    content: '';
    position: absolute;
    top: 0;
    right: 0;
    width: 5px;
    height: 100%;
    background: var(--teal);
  }

  .ref-card:nth-child(2)::before { background: #8e44ad; }
  .ref-card:nth-child(3)::before { background: #d35400; }
  .ref-card:nth-child(4)::before { background: #16a085; }
  .ref-card:nth-child(5)::before { background: var(--red); }
  .ref-card:nth-child(6)::before { background: #2c3e50; }

  .ref-header {
    display: flex;
    align-items: flex-start;
    gap: 16px;
    margin-bottom: 14px;
  }

  .ref-source-badge {
    background: var(--teal);
    color: white;
    font-size: 0.72rem;
    font-weight: 700;
    padding: 5px 12px;
    border-radius: 20px;
    white-space: nowrap;
    flex-shrink: 0;
    letter-spacing: 0.5px;
    margin-top: 4px;
  }

  .ref-card:nth-child(2) .ref-source-badge { background: #8e44ad; }
  .ref-card:nth-child(3) .ref-source-badge { background: #d35400; }
  .ref-card:nth-child(4) .ref-source-badge { background: #16a085; }
  .ref-card:nth-child(5) .ref-source-badge { background: var(--red); }
  .ref-card:nth-child(6) .ref-source-badge { background: #2c3e50; }

  .ref-card h4 {
    font-family: 'Amiri', serif;
    font-size: 1.15rem;
    color: var(--ink);
    margin-bottom: 4px;
  }

  .ref-card .ref-title-en {
    font-size: 0.82rem;
    color: var(--gray);
    margin-bottom: 10px;
    font-style: italic;
  }

  .ref-card p {
    font-size: 0.93rem;
    color: #444;
    line-height: 1.8;
  }

  .ref-tags {
    display: flex;
    flex-wrap: wrap;
    gap: 7px;
    margin-top: 14px;
  }

  .ref-tags span {
    background: rgba(0,0,0,0.05);
    border: 1px solid rgba(0,0,0,0.1);
    padding: 3px 10px;
    border-radius: 20px;
    font-size: 0.8rem;
    color: #555;
  }

  .ref-conclusion {
    background: linear-gradient(135deg, var(--teal) 0%, #0f2d45 100%);
    color: white;
    border-radius: 8px;
    padding: 30px 32px;
    margin-top: 30px;
  }

  .ref-conclusion h4 {
    font-family: 'Amiri', serif;
    font-size: 1.2rem;
    color: var(--gold-light);
    margin-bottom: 12px;
  }

  .ref-conclusion p {
    color: rgba(255,255,255,0.8);
    font-size: 0.95rem;
    line-height: 1.85;
  }

  /* ═══════ FOOTER ═══════ */
  .footer {
    background: var(--ink);
    color: rgba(255,255,255,0.4);
    text-align: center;
    padding: 28px;
    font-size: 0.82rem;
    letter-spacing: 1px;
  }

  /* ═══════ RESPONSIVE ═══════ */
  @media (max-width: 720px) {
    .intro-section .wrapper { grid-template-columns: 1fr; }
    .compare-grid { grid-template-columns: 1fr; }
    .pillars-grid { grid-template-columns: 1fr 1fr; }
    .stat-row { flex-direction: column; }
    .escalation-box { flex-direction: column; }
    .warning-grid { grid-template-columns: 1fr; }
    .leadership-traits { grid-template-columns: 1fr; }
    .leadership-solutions { grid-template-columns: 1fr; }
    .rescue-step { grid-template-columns: 1fr; }
  }

  @media (max-width: 480px) {
    .pillars-grid { grid-template-columns: 1fr; }
    .cover h1 { font-size: 1.9rem; }
  }

  /* Fade-in animation */
  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(20px); }
    to { opacity: 1; transform: translateY(0); }
  }

  .cover > * {
    animation: fadeUp 0.8s ease forwards;
  }

  .cover-label { animation-delay: 0.1s; opacity: 0; }
  .cover h1 { animation-delay: 0.3s; opacity: 0; }
  .cover-divider { animation-delay: 0.5s; opacity: 0; }
  .cover-subtitle { animation-delay: 0.7s; opacity: 0; }
</style>
</head>
<body>

<!-- ══════════════ COVER ══════════════ -->
<section class="cover">
  <div class="cover-grid"></div>
  <div class="cover-label">تقرير تحليلي في التحول الرقمي · ٢٠٢٦</div>
  <h1>التحول الرقمي بين <span>النضج المؤسسي</span> وعبادة المؤشرات</h1>
  <div class="cover-divider"></div>
  <p class="cover-subtitle">عندما تتحول معايير القياس إلى سبب للهدر والانحدار المؤسسي</p>

  <div class="cover-author">
    <div class="cover-author-avatar">إ</div>
    <div class="cover-author-info">
      <div class="cover-author-label">إعداد</div>
      <div class="cover-author-name">المهندس إبراهيم بن هميل</div>
      <div class="cover-author-bio">خبير تقني ومبتكر حلول رقمية · خبرة في التحول الرقمي بالقطاعين الخاص والحكومي</div>
    </div>
  </div>
  <div class="cover-ornament">رقمي</div>
  <div class="cover-scroll">تمرير للأسفل</div>
</section>


<!-- ══════════════ INTRO ══════════════ -->
<section class="intro-section">
  <div class="wrapper">
    <div class="intro-text">
      <p>الإشكالية الحقيقية في التحول الرقمي</p>
      <p>شهدت السنوات الأخيرة توسعاً كبيراً في برامج التحول الرقمي ومؤشرات قياس النضج الرقمي داخل الجهات الحكومية والخاصة، بوصفها أحد أهم الممكنات لرفع الكفاءة وتحسين الخدمات.</p>
      <p>إلا أن الإشكالية لا تتمثل في "التحول الرقمي" ذاته، بل في طريقة فهمه وإدارته. ففي بعض الحالات، لم يعد الهدف تطوير المؤسسة، بل أصبح الهدف الحقيقي <strong>تحقيق متطلبات المؤشر</strong> ولو على حساب المؤسسة نفسها.</p>
    </div>
    <div class="intro-image">
      <svg viewBox="0 0 600 280" xmlns="http://www.w3.org/2000/svg" style="width:100%;height:280px;display:block;border-radius:4px;">
        <defs>
          <linearGradient id="g1" x1="0%" y1="0%" x2="100%" y2="100%">
            <stop offset="0%" style="stop-color:#0f2d45"/>
            <stop offset="100%" style="stop-color:#1a5276"/>
          </linearGradient>
          <linearGradient id="g2" x1="0%" y1="0%" x2="100%" y2="0%">
            <stop offset="0%" style="stop-color:#c9a84c;stop-opacity:0.8"/>
            <stop offset="100%" style="stop-color:#e8d08a;stop-opacity:0.4"/>
          </linearGradient>
        </defs>
        <rect width="600" height="280" fill="url(#g1)"/>
        <!-- Grid lines -->
        <line x1="0" y1="56" x2="600" y2="56" stroke="rgba(201,168,76,0.08)" stroke-width="1"/>
        <line x1="0" y1="112" x2="600" y2="112" stroke="rgba(201,168,76,0.08)" stroke-width="1"/>
        <line x1="0" y1="168" x2="600" y2="168" stroke="rgba(201,168,76,0.08)" stroke-width="1"/>
        <line x1="0" y1="224" x2="600" y2="224" stroke="rgba(201,168,76,0.08)" stroke-width="1"/>
        <line x1="100" y1="0" x2="100" y2="280" stroke="rgba(201,168,76,0.08)" stroke-width="1"/>
        <line x1="200" y1="0" x2="200" y2="280" stroke="rgba(201,168,76,0.08)" stroke-width="1"/>
        <line x1="300" y1="0" x2="300" y2="280" stroke="rgba(201,168,76,0.08)" stroke-width="1"/>
        <line x1="400" y1="0" x2="400" y2="280" stroke="rgba(201,168,76,0.08)" stroke-width="1"/>
        <line x1="500" y1="0" x2="500" y2="280" stroke="rgba(201,168,76,0.08)" stroke-width="1"/>
        <!-- Network nodes -->
        <circle cx="120" cy="80" r="6" fill="#c9a84c" opacity="0.9"/>
        <circle cx="240" cy="140" r="8" fill="#c9a84c" opacity="0.7"/>
        <circle cx="360" cy="90" r="5" fill="#c9a84c" opacity="0.8"/>
        <circle cx="460" cy="160" r="7" fill="#c9a84c" opacity="0.6"/>
        <circle cx="540" cy="100" r="5" fill="#c9a84c" opacity="0.9"/>
        <circle cx="80"  cy="190" r="4" fill="#c9a84c" opacity="0.5"/>
        <circle cx="300" cy="210" r="6" fill="#c9a84c" opacity="0.7"/>
        <!-- Connection lines -->
        <line x1="120" y1="80" x2="240" y2="140" stroke="#c9a84c" stroke-width="1" opacity="0.25"/>
        <line x1="240" y1="140" x2="360" y2="90" stroke="#c9a84c" stroke-width="1" opacity="0.25"/>
        <line x1="360" y1="90" x2="460" y2="160" stroke="#c9a84c" stroke-width="1" opacity="0.25"/>
        <line x1="460" y1="160" x2="540" y2="100" stroke="#c9a84c" stroke-width="1" opacity="0.25"/>
        <line x1="80"  y1="190" x2="240" y2="140" stroke="#c9a84c" stroke-width="1" opacity="0.2"/>
        <line x1="240" y1="140" x2="300" y2="210" stroke="#c9a84c" stroke-width="1" opacity="0.2"/>
        <line x1="300" y1="210" x2="460" y2="160" stroke="#c9a84c" stroke-width="1" opacity="0.2"/>
        <!-- Glow center -->
        <circle cx="240" cy="140" r="40" fill="rgba(201,168,76,0.05)"/>
        <!-- Text -->
        <text x="30" y="258" font-family="Cairo, sans-serif" font-size="11" fill="rgba(255,255,255,0.35)" letter-spacing="2">التحول الرقمي المؤسسي</text>
        <!-- Gold accent bar -->
        <rect x="0" y="0" width="4" height="280" fill="url(#g2)"/>
      </svg>
    </div>
  </div>
</section>

<!-- ══════════════ CHAPTER 1 ══════════════ -->
<section class="chapter">
  <div class="wrapper">
    <div class="chapter-header">
      <div class="chapter-num">١</div>
      <div class="chapter-title-block">
        <h2>الفرق بين التحول الرقمي الحقيقي والتحول المرتبط بالمؤشرات</h2>
        <div class="ch-line"></div>
      </div>
    </div>

    <p class="prose">حين تُقاس المؤسسات بمعايير النضج الرقمي، يكون المفترض أن تتحرك نحو تحسين ذاتي حقيقي. غير أن ما يحدث في الواقع أحيانًا هو انحراف جوهري في الأولويات، إذ تتحول المؤسسة من خادمٍ للعمل إلى خادمٍ للمؤشر.</p>

    <div class="compare-grid">
      <div class="compare-card good">
        <div class="card-bg">✓</div>
        <h3><span class="icon">🎯</span> التحول الرقمي الحقيقي</h3>
        <ul>
          <li>تحسين الكفاءة التشغيلية</li>
          <li>تبسيط الإجراءات وتقليل التعقيد</li>
          <li>رفع جودة الخدمة للمستفيد</li>
          <li>اتخاذ القرار بالبيانات</li>
          <li>تحسين تجربة المستفيد</li>
          <li>تقليل التكاليف والهدر</li>
        </ul>
      </div>
      <div class="compare-card bad">
        <div class="card-bg">✗</div>
        <h3><span class="icon">📊</span> التحول المرتبط بالمؤشرات فقط</h3>
        <ul>
          <li>رفع درجات التقييم بأي وسيلة</li>
          <li>استعراض المبادرات والمشاريع</li>
          <li>تضخيم عدد المنصات والعقود</li>
          <li>إنجاز شكلي قابل للعرض</li>
          <li>تقليد الجهات الأخرى دون حاجة</li>
          <li>أثر مؤسسي ضعيف أو منعدم</li>
        </ul>
      </div>
    </div>

    <div class="pull-quote">
      <p>تنتقل المؤسسة من "التحول لخدمة العمل" إلى "العمل لخدمة التحول" — وهو انحراف خطير في فلسفة الإدارة المؤسسية.</p>
    </div>

  </div>
</section>

<div class="section-divider">· · ·</div>

<!-- ══════════════ CHAPTER 2 ══════════════ -->
<section class="chapter">
  <div class="wrapper">
    <div class="chapter-header">
      <div class="chapter-num">٢</div>
      <div class="chapter-title-block">
        <h2>لماذا تعد مؤشرات النضج الرقمي في أصلها منطقية؟</h2>
        <div class="ch-line"></div>
      </div>
    </div>

    <p class="prose">في جوهرها، تدور أغلب مؤشرات النضج الرقمي حول ممارسات إدارية وتقنية طبيعية يمكن تطويرها تدريجياً دون إنهاك الموارد. لكن الإشكالية تبدأ عندما تتحول هذه المؤشرات من <strong>أداة لتحسين المؤسسة</strong> إلى <strong>غاية مستقلة بحد ذاتها.</strong></p>

    <div class="stat-row">
      <div class="stat-item">
        <span class="stat-num">٦</span>
        <span class="stat-label">محاور رئيسية للنضج الرقمي الحقيقي تشمل: الحوكمة، البيانات، التكامل، الأتمتة، الأمن، وتجربة المستفيد</span>
      </div>
      <div class="stat-item">
        <span class="stat-num">٣</span>
        <span class="stat-label">أشكال للتحول الشكلي: الاستعراضي، الامتثالي، والمرتبط بالمؤشرات دون نضج حقيقي</span>
      </div>
      <div class="stat-item">
        <span class="stat-num">٤</span>
        <span class="stat-label">مظاهر رئيسية للانحراف في مشاريع التحول الرقمي غير الناضجة</span>
      </div>
    </div>

    <div class="image-band-wrapper">
      <svg class="image-band" viewBox="0 0 900 220" xmlns="http://www.w3.org/2000/svg" style="width:100%;height:220px;display:block;">
        <defs>
          <linearGradient id="db1" x1="0%" y1="0%" x2="100%" y2="100%">
            <stop offset="0%" style="stop-color:#0a1628"/>
            <stop offset="100%" style="stop-color:#1a3a5c"/>
          </linearGradient>
        </defs>
        <rect width="900" height="220" fill="url(#db1)"/>
        <!-- Dashboard cards -->
        <rect x="40" y="30" width="160" height="80" rx="6" fill="rgba(255,255,255,0.05)" stroke="rgba(201,168,76,0.2)" stroke-width="1"/>
        <rect x="220" y="30" width="160" height="80" rx="6" fill="rgba(255,255,255,0.05)" stroke="rgba(201,168,76,0.2)" stroke-width="1"/>
        <rect x="400" y="30" width="160" height="80" rx="6" fill="rgba(255,255,255,0.05)" stroke="rgba(201,168,76,0.2)" stroke-width="1"/>
        <rect x="580" y="30" width="160" height="80" rx="6" fill="rgba(255,255,255,0.05)" stroke="rgba(201,168,76,0.2)" stroke-width="1"/>
        <rect x="760" y="30" width="100" height="80" rx="6" fill="rgba(201,168,76,0.1)" stroke="rgba(201,168,76,0.3)" stroke-width="1"/>
        <!-- Card labels -->
        <text x="120" y="58" font-family="Cairo,sans-serif" font-size="9" fill="rgba(255,255,255,0.4)" text-anchor="middle">المشاريع</text>
        <text x="120" y="82" font-family="Cairo,sans-serif" font-size="22" fill="#c9a84c" text-anchor="middle" font-weight="bold">٢٤٧</text>
        <text x="300" y="58" font-family="Cairo,sans-serif" font-size="9" fill="rgba(255,255,255,0.4)" text-anchor="middle">المنصات</text>
        <text x="300" y="82" font-family="Cairo,sans-serif" font-size="22" fill="#c9a84c" text-anchor="middle" font-weight="bold">٨٣</text>
        <text x="480" y="58" font-family="Cairo,sans-serif" font-size="9" fill="rgba(255,255,255,0.4)" text-anchor="middle">العقود</text>
        <text x="480" y="82" font-family="Cairo,sans-serif" font-size="22" fill="#c9a84c" text-anchor="middle" font-weight="bold">١٢٩</text>
        <text x="660" y="58" font-family="Cairo,sans-serif" font-size="9" fill="rgba(255,255,255,0.4)" text-anchor="middle">الأثر الحقيقي</text>
        <text x="660" y="82" font-family="Cairo,sans-serif" font-size="22" fill="#e87070" text-anchor="middle" font-weight="bold">؟</text>
        <text x="810" y="58" font-family="Cairo,sans-serif" font-size="9" fill="rgba(201,168,76,0.8)" text-anchor="middle">الدرجة</text>
        <text x="810" y="82" font-family="Cairo,sans-serif" font-size="20" fill="#c9a84c" text-anchor="middle" font-weight="bold">٩٢٪</text>
        <!-- Bar chart -->
        <rect x="40" y="130" width="18" height="50" rx="2" fill="rgba(201,168,76,0.3)"/>
        <rect x="68" y="115" width="18" height="65" rx="2" fill="rgba(201,168,76,0.4)"/>
        <rect x="96" y="100" width="18" height="80" rx="2" fill="rgba(201,168,76,0.5)"/>
        <rect x="124" y="120" width="18" height="60" rx="2" fill="rgba(201,168,76,0.45)"/>
        <rect x="152" y="105" width="18" height="75" rx="2" fill="rgba(201,168,76,0.6)"/>
        <rect x="180" y="90" width="18" height="90" rx="2" fill="#c9a84c"/>
        <!-- Line chart overlay -->
        <polyline points="220,160 270,145 320,130 370,140 420,120 470,110 520,125 570,105" fill="none" stroke="#e87070" stroke-width="2" opacity="0.6"/>
        <!-- Grid lines -->
        <line x1="40" y1="180" x2="870" y2="180" stroke="rgba(255,255,255,0.06)" stroke-width="1"/>
        <line x1="40" y1="155" x2="870" y2="155" stroke="rgba(255,255,255,0.04)" stroke-width="1"/>
        <line x1="40" y1="130" x2="870" y2="130" stroke="rgba(255,255,255,0.04)" stroke-width="1"/>
        <!-- Caption -->
        <text x="870" y="210" font-family="Cairo,sans-serif" font-size="10" fill="rgba(255,255,255,0.3)" text-anchor="end" letter-spacing="1">مؤشرات النضج الرقمي · أداة أم غاية؟</text>
        <rect x="0" y="0" width="4" height="220" fill="rgba(201,168,76,0.5)"/>
      </svg>
      <span class="image-band-caption">مؤشرات النضج الرقمي · أداة أم غاية؟</span>
    </div>

  </div>
</section>

<div class="section-divider">· · ·</div>

<!-- ══════════════ CHAPTER 3 ══════════════ -->
<section class="chapter">
  <div class="wrapper">
    <div class="chapter-header">
      <div class="chapter-num">٣</div>
      <div class="chapter-title-block">
        <h2>مظاهر الانحراف في مشاريع التحول الرقمي</h2>
        <div class="ch-line"></div>
      </div>
    </div>

    <div class="manifestation">
      <h3><span class="mnum">١</span> شراء حلول لا تحتاجها المؤسسة</h3>
      <p>من أكثر المظاهر شيوعاً شراء منصات معقدة أو إطلاق مشاريع جديدة ليس لحاجة تشغيلية حقيقية، بل لأن "هذا مطلوب في القياس" أو "الجهات الأخرى تطبقه" أو "سيعطينا نقاطاً أعلى".</p>
      <div class="result-box">
        <strong>النتائج المترتبة</strong>
        <div class="result-tags">
          <span>تضخم تقني</span>
          <span>ارتفاع تكاليف التشغيل</span>
          <span>تعقيد البنية المؤسسية</span>
          <span>صعوبة الصيانة والاستدامة</span>
        </div>
      </div>
    </div>

    <div class="manifestation m2">
      <h3><span class="mnum">٢</span> تدمير الأنظمة المستقرة لصالح مشاريع استعراضية</h3>
      <p>في بعض المؤسسات تكون هناك أنظمة مستقرة وإجراءات فعالة وفرق تمتلك معرفة تراكمية، لكن يتم استبدال كل ذلك بمشاريع "إعادة بناء شاملة" فقط لإظهار مشروع جديد أو تحول كبير.</p>
      <p>وهنا تقع المؤسسة في أحد أخطر أنواع الهدر الرقمي.</p>
      <div class="result-box">
        <strong>ما تخسره المؤسسة</strong>
        <div class="result-tags">
          <span>الاستقرار التشغيلي</span>
          <span>المعرفة المؤسسية</span>
          <span>الوقت والموارد</span>
          <span>الثقة الداخلية</span>
        </div>
      </div>
    </div>

    <div class="manifestation m3">
      <h3><span class="mnum">٣</span> إنهاك الموارد البشرية</h3>
      <p>التحول الرقمي غير الناضج غالباً ما يعتمد على كثافة المبادرات والتغييرات المتسارعة والضغط الزمني غير الواقعي، فتتحول بيئة العمل إلى "حالة طوارئ مؤسسية دائمة".</p>
      <div class="result-box">
        <strong>العواقب البشرية</strong>
        <div class="result-tags">
          <span>احتراق وظيفي</span>
          <span>انخفاض الإنتاجية</span>
          <span>تسرب الكفاءات</span>
          <span>بقاء من يجيد "إدارة الصورة"</span>
        </div>
      </div>
    </div>

    <div class="manifestation m4">
      <h3><span class="mnum">٤</span> قياس النجاح بالمظاهر لا بالأثر</h3>
      <p>حين تنحرف المؤسسات عن جوهر التحول الرقمي، يصبح النجاح مرتبطًا بعدد المشاريع والمنصات والعقود والمبادرات وعروض PowerPoint، بدلًا من قياسه بتقليل الهدر ورفع الجودة وتحسين تجربة المستفيد.</p>
      <div class="result-box">
        <strong>ما يُقاس بدلًا من الأثر الحقيقي</strong>
        <div class="result-tags">
          <span>عدد المشاريع</span>
          <span>عدد المنصات</span>
          <span>عدد العقود</span>
          <span>عدد العروض التقديمية</span>
        </div>
      </div>
    </div>

  </div>
</section>


<!-- ══════════════ DARK ESCALATION ══════════════ -->
<section class="dark-section">
  <div class="wrapper">
    <h2>الانحدار المؤسسي الناتج عن عبادة المؤشرات</h2>
    <p>من أخطر ما يحدث عندما تسيطر عقلية المؤشرات على المؤسسة: أن المؤشر نفسه يتحول إلى سبب مباشر لانحدارها. وتدخل المؤسسة في دوامة يصعب الخروج منها، لأن الاعتراف بالفشل يعني ضمنياً الاعتراف بسوء الإدارة أو الهدر المالي.</p>
    <p>ولذلك تستمر بعض الجهات في مشاريع متعثرة رغم وضوح آثارها السلبية. وذلك عبر: التوسع غير المدروس، الإنفاق المتسارع، تراكم المشاريع، ضعف الاستقرار التقني، وإنهاك الكفاءات.</p>

    <div class="escalation-box">
      <div class="ebox-icon">⚠️</div>
      <div>
        <h4>ظاهرة Escalation of Commitment</h4>
        <p>في علم الإدارة والسلوك التنظيمي توجد ظاهرة معروفة تعني: استمرار القيادات في دعم مشروع متعثر فقط لأن التراجع عنه أصبح مكلفاً سياسياً أو إدارياً أو معنوياً. وهذه الظاهرة تظهر كثيرًا في مشاريع التحول الرقمي الضخمة، حين يصبح إيقاف المشروع أو الاعتراف بعدم جدواه أصعب من الاستمرار فيه رغم الخسائر.</p>
      </div>
    </div>
  </div>
</section>


<!-- ══════════════ PILLARS ══════════════ -->
<section class="pillars-section">
  <div class="wrapper">
    <h2>التحول الرقمي الصحي… كيف يكون؟</h2>
    <p class="sec-subtitle">التحول الرقمي الناضج لا يقوم على كثرة المشاريع أو تضخم المنصات، بل على هذه المبادئ الستة</p>

    <div class="image-band-wrapper" style="margin-bottom: 40px;">
      <svg viewBox="0 0 900 180" xmlns="http://www.w3.org/2000/svg" style="width:100%;height:180px;display:block;">
        <defs>
          <linearGradient id="tg1" x1="0%" y1="0%" x2="100%" y2="0%">
            <stop offset="0%" style="stop-color:#0f2d45"/>
            <stop offset="60%" style="stop-color:#1a5276"/>
            <stop offset="100%" style="stop-color:#0f2d45"/>
          </linearGradient>
        </defs>
        <rect width="900" height="180" fill="url(#tg1)"/>
        <!-- Circular progress indicators -->
        <circle cx="120" cy="90" r="50" fill="none" stroke="rgba(255,255,255,0.05)" stroke-width="10"/>
        <circle cx="120" cy="90" r="50" fill="none" stroke="#c9a84c" stroke-width="10" stroke-dasharray="251" stroke-dashoffset="60" transform="rotate(-90 120 90)" opacity="0.8"/>
        <text x="120" y="87" font-family="Cairo,sans-serif" font-size="18" fill="white" text-anchor="middle" font-weight="bold">٧٦٪</text>
        <text x="120" y="103" font-family="Cairo,sans-serif" font-size="8" fill="rgba(255,255,255,0.5)" text-anchor="middle">كفاءة تشغيلية</text>

        <circle cx="270" cy="90" r="50" fill="none" stroke="rgba(255,255,255,0.05)" stroke-width="10"/>
        <circle cx="270" cy="90" r="50" fill="none" stroke="#2ecc71" stroke-width="10" stroke-dasharray="251" stroke-dashoffset="90" transform="rotate(-90 270 90)" opacity="0.7"/>
        <text x="270" y="87" font-family="Cairo,sans-serif" font-size="18" fill="white" text-anchor="middle" font-weight="bold">٦٤٪</text>
        <text x="270" y="103" font-family="Cairo,sans-serif" font-size="8" fill="rgba(255,255,255,0.5)" text-anchor="middle">رضا المستفيد</text>

        <circle cx="420" cy="90" r="50" fill="none" stroke="rgba(255,255,255,0.05)" stroke-width="10"/>
        <circle cx="420" cy="90" r="50" fill="none" stroke="#3498db" stroke-width="10" stroke-dasharray="251" stroke-dashoffset="40" transform="rotate(-90 420 90)" opacity="0.8"/>
        <text x="420" y="87" font-family="Cairo,sans-serif" font-size="18" fill="white" text-anchor="middle" font-weight="bold">٨٤٪</text>
        <text x="420" y="103" font-family="Cairo,sans-serif" font-size="8" fill="rgba(255,255,255,0.5)" text-anchor="middle">استدامة الخدمة</text>

        <!-- Divider -->
        <line x1="510" y1="30" x2="510" y2="150" stroke="rgba(201,168,76,0.15)" stroke-width="1"/>

        <!-- Right side text block -->
        <text x="860" y="70" font-family="Cairo,sans-serif" font-size="14" fill="white" text-anchor="end" font-weight="600">الاستدامة التشغيلية</text>
        <line x1="690" y1="80" x2="860" y2="80" stroke="rgba(201,168,76,0.4)" stroke-width="1.5"/>
        <text x="860" y="100" font-family="Cairo,sans-serif" font-size="10" fill="rgba(255,255,255,0.5)" text-anchor="end">أساس النضج الرقمي الحقيقي</text>
        <text x="860" y="125" font-family="Cairo,sans-serif" font-size="9" fill="rgba(201,168,76,0.7)" text-anchor="end">المؤسسة الناضجة · تعمل بكفاءة · تخدم باستمرار</text>
        <rect x="0" y="0" width="4" height="180" fill="rgba(201,168,76,0.5)"/>
      </svg>
      <span class="image-band-caption">الاستدامة التشغيلية · أساس النضج الرقمي الحقيقي</span>
    </div>

    <div class="pillars-grid">
      <div class="pillar">
        <span class="pillar-icon">🔍</span>
        <h4>حل المشكلات الحقيقية</h4>
        <p>التركيز على احتياجات تشغيلية فعلية لا على متطلبات المؤشر</p>
      </div>
      <div class="pillar">
        <span class="pillar-icon">🏛️</span>
        <h4>الحفاظ على ما يعمل</h4>
        <p>عدم تدمير الأنظمة المستقرة لصالح مشاريع استعراضية</p>
      </div>
      <div class="pillar">
        <span class="pillar-icon">📈</span>
        <h4>التطوير التدريجي</h4>
        <p>بناء النضج خطوة بخطوة بدلًا من قفزات كبيرة غير مدروسة</p>
      </div>
      <div class="pillar">
        <span class="pillar-icon">🧠</span>
        <h4>بناء المعرفة المؤسسية</h4>
        <p>الاستثمار في الكفاءات البشرية والخبرة التراكمية</p>
      </div>
      <div class="pillar">
        <span class="pillar-icon">⚡</span>
        <h4>الاستفادة من المتاح</h4>
        <p>توظيف الحلول الموجودة بكفاءة قبل اللجوء لحلول جديدة</p>
      </div>
      <div class="pillar">
        <span class="pillar-icon">🎯</span>
        <h4>تقليل التعقيد</h4>
        <p>البساطة التشغيلية وتقليل الهدر مؤشران حقيقيان للنضج</p>
      </div>
    </div>

    <div class="pull-quote" style="margin-top: 40px;">
      <p>المؤسسة الناضجة رقمياً ليست التي تمتلك أكبر عدد من الأنظمة، بل التي تعمل بكفاءة وتخدم المستفيد بسرعة وتستطيع الاستمرار بثبات واستدامة.</p>
    </div>

  </div>
</section>


<!-- ══════════════ WARNING SIGNS ══════════════ -->
<section class="warning-section">
  <div class="wrapper">
    <div class="chapter-header">
      <div class="chapter-num" style="color:var(--red);">٤</div>
      <div class="chapter-title-block">
        <h2 style="color:var(--red);">كيف تعرف المؤسسة أنها دخلت مرحلة الخطر؟</h2>
        <div class="ch-line" style="background:var(--red);"></div>
      </div>
    </div>
    <p class="prose">حين تصل المؤسسة إلى مرحلة يصبح فيها "التحول الرقمي" عبئاً عليها بدل أن يكون ممكناً لها، فالمشكلة غالباً لم تعد تقنية فقط، بل أصبحت مشكلة قيادة وحوكمة وثقافة إدارية وآلية اتخاذ قرار. هناك مؤشرات واضحة تكشف أن المؤسسة دخلت منطقة الخطر:</p>

    <div class="warning-grid">
      <div class="warning-item"><span class="wi">⚠</span> كثرة المشاريع وقلة الأثر الحقيقي</div>
      <div class="warning-item"><span class="wi">⚠</span> ارتفاع الإنفاق مع ضعف التحسن التشغيلي</div>
      <div class="warning-item"><span class="wi">⚠</span> تكرار إعادة بناء الأنظمة باستمرار</div>
      <div class="warning-item"><span class="wi">⚠</span> تضخم عدد الموردين والاستشاريين</div>
      <div class="warning-item"><span class="wi">⚠</span> فقدان الكفاءات الداخلية وتسربها</div>
      <div class="warning-item"><span class="wi">⚠</span> الاعتماد على العروض أكثر من التشغيل الحقيقي</div>
      <div class="warning-item"><span class="wi">⚠</span> ارتفاع مقاومة الموظفين للتحول</div>
      <div class="warning-item"><span class="wi">⚠</span> كثرة المبادرات المتعارضة وتشتت الأولويات</div>
      <div class="warning-item"><span class="wi">⚠</span> ضعف استقرار الأنظمة والخدمات</div>
      <div class="warning-item"><span class="wi">⚠</span> عدم القدرة على شرح العائد الحقيقي مما صُرف</div>
    </div>

    <div class="diagnosis-box">
      <p>حين تظهر هذه الأعراض مجتمعة، فالمؤسسة غالباً دخلت ما يمكن وصفه بـ <strong>"التضخم الرقمي المؤسسي"</strong> — وهو حالة تحتاج إعادة ضبط شاملة لا مزيداً من المبادرات.</p>
    </div>
  </div>
</section>

<div class="section-divider">· · ·</div>

<!-- ══════════════ RESCUE SECTION ══════════════ -->
<section class="rescue-section">
  <div class="wrapper">
    <div class="chapter-header">
      <div class="chapter-num">٥</div>
      <div class="chapter-title-block">
        <h2>أفضل الحلول لإنقاذ المؤسسة</h2>
        <div class="ch-line"></div>
      </div>
    </div>
    <p class="sec-subtitle">الحل لا يكون بمجرد تغيير نظام أو شراء منصة جديدة، بل يحتاج إلى إعادة ضبط مؤسسي كامل</p>

    <div class="rescue-step">
      <div class="rescue-step-num">١</div>
      <div>
        <h4>إيقاف النزيف قبل إطلاق أي مبادرات جديدة</h4>
        <p>أكبر خطأ تقع فيه المؤسسات المتعثرة: أنها تعالج الفشل بمزيد من المشاريع. أول خطوة صحيحة هي التوقف المؤقت، ومراجعة الواقع، وتجميد التوسع غير الضروري، وإعادة تقييم الأولويات.</p>
        <div class="tip-box">المؤسسة المنهكة لا تحتاج "مزيداً من التحول"، بل تحتاج استعادة الاتزان التشغيلي أولًا.</div>
      </div>
    </div>

    <div class="rescue-step">
      <div class="rescue-step-num">٢</div>
      <div>
        <h4>العودة إلى السؤال الجوهري</h4>
        <p>يجب أن تعود المؤسسة لسؤال بسيط جداً: "ما المشكلة التشغيلية الحقيقية التي نحاول حلها؟" وليس: ما الذي يرفع الدرجة؟ أو ما الذي يبدو متطورًا؟ أو ما الذي يثير إعجاب الجهات الأخرى؟</p>
        <div class="tip-box">التحول الصحي يبدأ من احتياج تشغيلي حقيقي، أو مشكلة واضحة، أو فرصة تحسين ملموسة.</div>
      </div>
    </div>

    <div class="rescue-step">
      <div class="rescue-step-num">٣</div>
      <div>
        <h4>إجراء مراجعة مستقلة ومحايدة</h4>
        <p>المؤسسات المتعثرة رقمياً تحتاج جهة مراجعة مستقلة، محايدة، غير مرتبطة بالمشاريع السابقة، وغير متأثرة سياسياً بالإدارة الحالية. حتى تستطيع الإجابة بوضوح: ما الذي نجح؟ ما الذي فشل؟ ما الذي يجب إيقافه؟</p>
        <div class="tip-box">الإدارات المتورطة غالباً لا تستطيع تقييم نفسها بموضوعية — المراجعة المستقلة ضرورة لا رفاهية.</div>
      </div>
    </div>

    <div class="rescue-step">
      <div class="rescue-step-num">٤</div>
      <div>
        <h4>إعادة الاعتبار للكفاءات الداخلية</h4>
        <p>من أخطر آثار التحول الفوضوي: تهميش أصحاب الخبرة الحقيقيين داخل المؤسسة، وهم غالباً أكثر من يفهم أين المشكلة الحقيقية، وما الذي يمكن تطويره فعلاً، وما الذي يجب الحفاظ عليه. بعض القيادات تفضل الاستشاري الخارجي ذا العرض الجذاب حتى لو كان فهمه للمؤسسة سطحياً.</p>
        <div class="tip-box">المعرفة المؤسسية التراكمية كنز لا يُعوَّض — حمايتها جزء أصيل من التحول الصحي.</div>
      </div>
    </div>

    <div class="rescue-step">
      <div class="rescue-step-num">٥</div>
      <div>
        <h4>التحول التدريجي بدل "الهدم وإعادة البناء"</h4>
        <p>أغلب المؤسسات الناجحة رقمياً عالمياً لم تنجح عبر الثورات التقنية المفاجئة، بل عبر التحسين التراكمي والتطوير المرحلي والتحديث الذكي. أي: الاحتفاظ بما يعمل جيدًا، وتطوير نقاط الضعف فقط.</p>
        <div class="tip-box">هذا يقلل المخاطر، ويحفظ الاستقرار، ويقلل مقاومة التغيير، ويحافظ على ثقة الفرق الداخلية.</div>
      </div>
    </div>
  </div>
</section>

<div class="section-divider">· · ·</div>

<!-- ══════════════ LEADERSHIP ══════════════ -->
<section class="leadership-section">
  <div class="wrapper">
    <div class="chapter-header">
      <div class="chapter-num" style="color:var(--gold); opacity:0.7;">٦</div>
      <div class="chapter-title-block">
        <h2 style="color:var(--gold);">كيف تتعامل المؤسسة مع القيادات الفاشلة؟</h2>
        <div class="ch-line" style="background:var(--gold);"></div>
      </div>
    </div>
    <p class="sec-subtitle">هذه أصعب نقطة، لأن المشكلة هنا ليست تقنية بل سلطوية وتنظيمية</p>

    <p style="color:rgba(255,255,255,0.75); margin-bottom: 24px; font-size: 1rem;">القيادات الفاشلة في التحول الرقمي غالباً تتصف بسمات مشتركة تجعلها عائقاً أمام الإصلاح الحقيقي. وليس كل قائد متحمس للتحول الرقمي قائدًا ناضجًا رقمياً:</p>

    <div class="leadership-traits">
      <div class="trait-item">ربط النجاح بالصورة الإعلامية لا بالأثر التشغيلي</div>
      <div class="trait-item">تضخيم الإنجازات وإخفاء الإخفاقات</div>
      <div class="trait-item">تجاهل التحذيرات الفنية من المختصين</div>
      <div class="trait-item">استبعاد المعارضين وتهميش أصوات الخبرة</div>
      <div class="trait-item">الاعتماد المفرط على الاستشاريين الخارجيين</div>
      <div class="trait-item">خلق بيئة خوف تمنع النقد الصريح</div>
      <div class="trait-item">اعتبار أي اعتراض "مقاومة للتغيير"</div>
      <div class="trait-item">إدارة الصورة بدل إدارة الواقع</div>
    </div>

    <div class="leadership-solutions">
      <div class="ls-card">
        <h4>⚖️ الحوكمة لا المواجهة الفردية</h4>
        <p>أخطر خطأ: تحويل المشكلة إلى صراع شخصي. القيادات الفاشلة تتقن الإدارة السياسية وإعادة تشكيل الرواية. الحل الصحيح يكون عبر الحوكمة والمؤشرات الحقيقية والتدقيق والشفافية.</p>
      </div>
      <div class="ls-card">
        <h4>📊 ربط المشاريع بالأثر لا بالمظاهر</h4>
        <p>يجب أن تُسأل أي قيادة: هل تحسنت الخدمة؟ هل انخفضت التكاليف؟ هل زادت الإنتاجية؟ هل قل التعقيد؟ — وليس: كم منصة أطلقت؟ أو كم شهادة حصلت؟</p>
      </div>
      <div class="ls-card">
        <h4>🎙️ تمكين الصوت الفني الحقيقي</h4>
        <p>المؤسسات تنهار عندما يُقصى المختصون والمهندسون وأصحاب الخبرة التشغيلية. من أهم الحلول: وجود قنوات مؤسسية تحمي الرأي الفني، خصوصًا عند الاعتراض على مشاريع عالية المخاطر.</p>
      </div>
      <div class="ls-card">
        <h4>🔄 التغيير القيادي عند فقدان الثقة</h4>
        <p>أحيانًا تصل المؤسسة لمرحلة تكون فيها الفوضى التشغيلية مرتبطة مباشرة بقيادة معينة. هنا يصبح تغيير القيادة ليس عقوبة، بل ضرورة لاستعادة الاتزان المؤسسي.</p>
      </div>
    </div>

    <div class="danger-quote">
      <p>الفشل الرقمي لا يظهر فجأة — بل يبدأ تدريجياً عبر تبرير الإنفاق، وتجاهل التحذيرات، وإقصاء الكفاءات، وتضخيم الإنجازات. ثم تستيقظ المؤسسة بعد سنوات لتكتشف: <br><br>نجاح شكلي… وانهيار داخلي صامت.</p>
    </div>
  </div>
</section>

<div class="section-divider">· · ·</div>

<!-- ══════════════ REFERENCES ══════════════ -->
<section class="references-section">
  <div class="wrapper">
    <div class="chapter-header">
      <div class="chapter-num" style="color: #8a7a5a; opacity:0.7;">٧</div>
      <div class="chapter-title-block">
        <h2>المصادر والمراجع العلمية</h2>
        <div class="ch-line" style="background: #8a7a5a;"></div>
      </div>
    </div>
    <p class="sec-subtitle">هذا الطرح مدعوم بأدبيات إدارية وتقنية حديثة تؤكد أن أغلب فشل التحول الرقمي سببه إداري وتنظيمي أكثر من كونه تقنياً</p>

    <div class="ref-card">
      <div class="ref-header">
        <span class="ref-source-badge">McKinsey & Company</span>
        <div>
          <h4>فشل أغلب مشاريع التحول الرقمي</h4>
          <div class="ref-title-en">Digital Transformation Reports — McKinsey Global Institute</div>
        </div>
      </div>
      <p>تُعد تقارير McKinsey من أشهر المراجع عالمياً في هذا المجال، وتؤكد أن نسبة كبيرة من مشاريع التحول الرقمي لا تحقق أهدافها. من أبرز ما تطرحه: التركيز على التقنية دون إعادة تصميم المؤسسة يؤدي للفشل، وغياب الحوكمة الواضحة يضاعف التعقيد، والتوسع السريع في المبادرات الرقمية يخلق "فوضى تشغيلية". كما تناولت مشكلة Technical Debt أو "الدين التقني" وتراكم الحلول المؤقتة نتيجة القرارات غير المدروسة.</p>
      <div class="ref-tags">
        <span>التحول الرقمي</span>
        <span>الحوكمة</span>
        <span>الدين التقني</span>
        <span>إدارة المخاطر</span>
      </div>
    </div>

    <div class="ref-card">
      <div class="ref-header">
        <span class="ref-source-badge">Harvard Kennedy School</span>
        <div>
          <h4>حالة التحول الرقمي الحكومي</h4>
          <div class="ref-title-en">2020 State of Digital Transformation — Harvard Kennedy School</div>
        </div>
      </div>
      <p>تناولت هذه الورقة التحول الرقمي الحكومي، وركزت على أن نجاح التحول لا يرتبط فقط بالتقنيات، بل بالحوكمة وبناء القدرات والتنسيق المؤسسي ووضوح الرؤية التشغيلية. وأكدت أن كثيرًا من الجهات تقع في تضخم المبادرات وتشتت الأولويات والتركيز على "الرقمنة الشكلية" بدل التحسين الحقيقي للخدمات.</p>
      <div class="ref-tags">
        <span>التحول الحكومي</span>
        <span>بناء القدرات</span>
        <span>الرقمنة الشكلية</span>
      </div>
    </div>

    <div class="ref-card">
      <div class="ref-header">
        <span class="ref-source-badge">London School of Economics</span>
        <div>
          <h4>قصة تحول رقمي فاشل</h4>
          <div class="ref-title-en">The Story of One Failed Digital Transformation — LSE</div>
        </div>
      </div>
      <p>توضح هذه المقالة كيف تفشل مشاريع التحول رغم الحماس الإداري العالي، بسبب: تجاهل الواقع التشغيلي، وإنهاك الموظفين، وضعف التبني الحقيقي، والانفصال بين الإدارة العليا والواقع اليومي للعمل. وهي تدعم مباشرة فكرة "التحول الذي يتحول إلى عبء على المؤسسة نفسها".</p>
      <div class="ref-tags">
        <span>إنهاك الموظفين</span>
        <span>فشل التبني</span>
        <span>الانفصال الإداري</span>
      </div>
    </div>

    <div class="ref-card">
      <div class="ref-header">
        <span class="ref-source-badge">UC Berkeley</span>
        <div>
          <h4>الدين التقني يقتل التحول الرقمي</h4>
          <div class="ref-title-en">Technical Debt Is Killing Digital Transformation — University of California, Berkeley</div>
        </div>
      </div>
      <p>من أقوى المقالات الداعمة لهذا الطرح، إذ تنتقد تحديدًا أسلوب "الهدم وإعادة البناء" والتحول السريع غير المدروس والتركيز على التخلص من الأنظمة القديمة بشكل جذري. وتوصي بالتحول التدريجي وإدارة التعقيد والتركيز على القيمة التشغيلية الفعلية.</p>
      <div class="ref-tags">
        <span>الدين التقني</span>
        <span>التحول التدريجي</span>
        <span>إدارة التعقيد</span>
        <span>القيمة التشغيلية</span>
      </div>
    </div>

    <div class="ref-card">
      <div class="ref-header">
        <span class="ref-source-badge">السلوك التنظيمي</span>
        <div>
          <h4>ظاهرة التصعيد في الالتزام</h4>
          <div class="ref-title-en">Escalation of Commitment — Organizational Behavior Theory</div>
        </div>
      </div>
      <p>من أشهر المفاهيم في السلوك التنظيمي، ويعني استمرار الإدارة في مشروع متعثر فقط لأن التراجع أصبح محرجاً أو مكلفاً سياسياً. يُستخدم كثيرًا لتحليل مشاريع التحول الرقمي الفاشلة ومشاريع ERP والمشاريع الحكومية الضخمة، ويفسر لماذا تستمر بعض القيادات في مشاريع مرهقة رغم وضوح آثارها السلبية.</p>
      <div class="ref-tags">
        <span>السلوك التنظيمي</span>
        <span>إدارة المشاريع</span>
        <span>فشل ERP</span>
        <span>القرارات الإدارية</span>
      </div>
    </div>

    <div class="ref-card">
      <div class="ref-header">
        <span class="ref-source-badge">أدبيات ERP</span>
        <div>
          <h4>فشل مشاريع ERP ودروسها</h4>
          <div class="ref-title-en">ERP Implementation Failure Literature — Global Case Studies</div>
        </div>
      </div>
      <p>تُعد أدبيات فشل مشاريع ERP من أشهر الأمثلة العالمية على الهدر والتعقيد والانفصال بين التقنية والواقع التشغيلي. بيّنت كثير من الدراسات أن إعادة بناء المؤسسة بالكامل تقنياً دون نضج تنظيمي يؤدي غالباً إلى انخفاض الإنتاجية والمقاومة الداخلية والفشل التشغيلي.</p>
      <div class="ref-tags">
        <span>فشل ERP</span>
        <span>النضج التنظيمي</span>
        <span>مقاومة التغيير</span>
        <span>إدارة التغيير</span>
      </div>
    </div>

    <div class="ref-conclusion">
      <h4>الخلاصة العلمية</h4>
      <p>هذا الطرح ليس مجرد "رأي شخصي"، بل يتقاطع مع مدارس إدارية وتقنية حديثة تؤكد أن أخطر أخطاء التحول الرقمي هي: تحويل المؤشرات إلى غاية، وتضخيم المشاريع على حساب القيمة، وإقصاء المختصين التشغيليين، والإدارة الاستعراضية للتحول. وأن المؤسسات قد تصل فعلًا إلى مرحلة "نجاح شكلي في المؤشرات… وفشل داخلي في الواقع التشغيلي."</p>
    </div>
  </div>
</section>

<div class="section-divider">· · ·</div>


<section class="conclusion">
  <div class="wrapper">
    <h2>خاتمة</h2>
    <p>التحول الرقمي ليس سباقاً نحو "تحقيق المؤشرات"، بل رحلة لتحسين المؤسسة نفسها. وعندما تصبح المؤشرات هدفًا منفصلًا عن الواقع التشغيلي، يتحول التحول الرقمي من أداة للنهوض المؤسسي إلى مصدر للهدر والتشتت والإنهاك الإداري والبشري.</p>

    <div class="final-quote">
      <p>أخطر ما قد تواجهه المؤسسات ليس ضعف التحول الرقمي، بل وجود قيادة ترى أن نجاح المؤسسة يُقاس بدرجة المؤشر… لا بأثر التحول الحقيقي.</p>
    </div>
  </div>
</section>


<div class="footer">
  إعداد: المهندس إبراهيم بن هميل · خبير تقني ومبتكر حلول رقمية · تقرير تحليلي في التحول الرقمي ٢٠٢٦
</div>

</body>
</html>