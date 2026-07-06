<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Verbs of Liking - Ôn Tập</title>
<style>
:root{
  --green-1:#eafaf1;
  --green-2:#d1f2e1;
  --green-3:#a7e8c8;
  --green-4:#6fcf9e;
  --green-5:#3fa878;
  --green-dark:#276749;
  --leaf:#e6f7ed;
  --card-bg:#ffffff;
  --correct:#22c55e;
  --wrong:#ef4444;
}
*{box-sizing:border-box;}
body{
  margin:0;
  font-family:'Segoe UI','Roboto',Arial,sans-serif;
  background:linear-gradient(135deg,#eafaf1 0%, #dff7ea 45%, #f0fdf4 100%);
  color:#1e3a2f;
  min-height:100vh;
  position:relative;
  overflow-x:hidden;
}
.floaty{
  position:fixed; font-size:32px; opacity:0.17; z-index:0;
  animation:float 8s ease-in-out infinite; pointer-events:none;
}
@keyframes float{
  0%,100%{transform:translateY(0px) rotate(0deg);}
  50%{transform:translateY(-20px) rotate(8deg);}
}
.f1{top:5%;left:4%;}
.f2{top:14%;right:6%;animation-delay:1.2s;}
.f3{bottom:16%;left:6%;animation-delay:2.4s;}
.f4{bottom:6%;right:8%;animation-delay:1.8s;}
.f5{top:46%;left:2%;animation-delay:3s;}
.f6{top:58%;right:3%;animation-delay:2s;}
.f7{top:28%;left:48%;animation-delay:4s;}

.wrap{max-width:940px; margin:0 auto; padding:26px 18px 60px; position:relative; z-index:1;}
header{text-align:center; margin-bottom:16px;}
header h1{
  font-size:clamp(21px,4vw,29px);
  background:linear-gradient(90deg,var(--green-5),#0d9488);
  -webkit-background-clip:text; background-clip:text; color:transparent;
  margin:0 0 6px;
}
header p{color:#2f855a; font-size:14.5px; margin:0;}

.theory-box{
  background:#fff; border:2px dashed var(--green-4); border-radius:18px;
  padding:16px 18px; margin:16px 0 24px; font-size:13.5px; color:#276749; line-height:1.75;
}
.theory-box .title{font-weight:700; color:var(--green-5); font-size:15px; display:block; margin-bottom:6px;}
.theory-box b{color:#0f766e;}

.tabs{display:flex; flex-wrap:wrap; gap:8px; justify-content:center; margin-bottom:22px;}
.tab-btn{
  border:2px solid var(--green-3); background:#ffffffaa; color:var(--green-5);
  padding:10px 15px; border-radius:16px; cursor:pointer; font-weight:600; font-size:13px; transition:all .2s;
}
.tab-btn:hover{background:var(--green-1);}
.tab-btn.active{
  background:linear-gradient(90deg,var(--green-4),#0d9488); color:#fff; border-color:transparent;
  box-shadow:0 4px 14px rgba(63,168,120,0.35);
}

.panel{display:none;}
.panel.active{display:block; animation:fadein .35s ease;}
@keyframes fadein{from{opacity:0;transform:translateY(8px);}to{opacity:1;transform:translateY(0);}}

.section-title{
  font-size:18px; color:var(--green-dark); margin:6px 0 10px;
  padding-left:10px; border-left:5px solid var(--green-4);
}
.section-sub{font-size:13px; color:#3fa878; margin:-4px 0 14px 15px; font-style:italic;}

/* ---- Intensity ladder ---- */
.ladder{
  background:#fff; border:2px solid var(--green-2); border-radius:18px;
  padding:16px 18px; margin-bottom:20px;
}
.rung{
  display:flex; align-items:center; gap:10px; padding:7px 10px; border-radius:10px; margin-bottom:6px;
  font-weight:600; font-size:14px;
}
.rung .bar{height:10px; border-radius:6px;}
.rung.r1{background:#dcfce7;} .rung.r1 .bar{width:100%; background:#16a34a;}
.rung.r2{background:#e6f7ed;} .rung.r2 .bar{width:85%; background:#22c55e;}
.rung.r3{background:#f0fdf4;} .rung.r3 .bar{width:65%; background:#4ade80;}
.rung.r4{background:#fefce8;} .rung.r4 .bar{width:45%; background:#facc15;}
.rung.r5{background:#fff7ed;} .rung.r5 .bar{width:65%; background:#fb923c;}
.rung.r6{background:#fef2f2;} .rung.r6 .bar{width:85%; background:#f87171;}
.rung.r7{background:#fee2e2;} .rung.r7 .bar{width:100%; background:#dc2626;}
.rung .label{flex:0 0 190px;}
.rung .bar-wrap{flex:1; background:#f1f5f9; border-radius:6px;}

/* ---- pattern chunk cards ---- */
.chunk-card{
  background:#fff; border:2px solid var(--green-2); border-left:6px solid var(--green-4);
  border-radius:16px; padding:14px 18px; margin-bottom:14px;
}
.chunk-card h3{margin:0 0 8px; color:var(--green-dark); font-size:15.5px;}
.verb-chip{
  display:inline-block; background:var(--green-1); border:1.5px solid var(--green-3); color:var(--green-dark);
  padding:4px 10px; border-radius:14px; font-size:13px; font-weight:600; margin:3px 4px 3px 0;
}
.example-row{font-size:13.5px; color:#374151; margin-top:6px; padding:6px 10px; background:var(--leaf); border-radius:8px;}
.example-row b{color:var(--green-5);}

.expr-card{
  background:#fff; border:2px solid var(--green-2); border-radius:14px; padding:12px 16px; margin-bottom:10px;
}
.expr-card .expr{color:var(--green-5); font-weight:700; font-size:14.5px;}
.expr-card .expr-meaning{font-size:13.5px; color:#374151; margin:3px 0;}
.expr-card .expr-ex{font-size:13px; color:#4b5563; font-style:italic;}

.cat-grid{display:flex; flex-wrap:wrap; gap:10px; margin-bottom:8px;}
.cat-item{
  background:#fff; border:2px solid var(--green-2); border-radius:14px; padding:8px 12px;
  display:flex; align-items:center; gap:8px; font-size:14px; font-weight:600; color:var(--green-dark);
}
.cat-item select{border:1.5px solid var(--green-3); border-radius:8px; padding:4px 6px; font-size:13px; color:var(--green-dark); background:var(--green-1);}
.cat-item.correct{border-color:var(--correct); background:#f0fdf4;}
.cat-item.wrong{border-color:var(--wrong); background:#fff1f2;}

/* ---- Exercise sentences ---- */
.sentence-card{
  background:var(--card-bg); border:2px solid var(--green-2); border-radius:14px;
  padding:13px 16px; margin-bottom:11px; line-height:2; font-size:14.5px;
}
.sentence-card .num{color:var(--green-5); font-weight:700; margin-right:4px;}
.blank-input{
  border:none; border-bottom:2.5px solid var(--green-4); background:var(--green-1);
  padding:3px 7px; font-size:14px; font-family:inherit; width:110px; text-align:center;
  border-radius:6px 6px 0 0; color:var(--green-dark); font-weight:600;
}
.blank-input:focus{outline:none; background:#fff; border-bottom-color:#0d9488;}
.blank-input.correct{background:#f0fdf4; border-bottom-color:var(--correct); color:#15803d;}
.blank-input.wrong{background:#fff1f2; border-bottom-color:var(--wrong); color:#be123c;}
.explain-box{
  display:none; margin-top:8px; font-size:13px; background:var(--leaf); border-radius:8px; padding:8px 10px; color:#276749;
}
.explain-box b{color:var(--green-5);}

/* ---- MCQ ---- */
.q-card{
  background:var(--card-bg); border:2px solid var(--green-2); border-left:6px solid var(--green-4);
  border-radius:16px; padding:15px 18px; margin-bottom:13px;
}
.q-text{font-size:14.5px; margin-bottom:9px; line-height:1.6; font-weight:600;}
.options{display:flex; flex-direction:column; gap:7px;}
.option{
  display:flex; align-items:center; gap:8px; background:var(--green-1); border:1.5px solid transparent;
  border-radius:10px; padding:7px 11px; font-size:13.5px; cursor:pointer; transition:all .15s;
}
.option:hover{border-color:var(--green-3);}
.option input{accent-color:var(--green-5);}
.option.opt-correct{background:#dcfce7; border-color:var(--correct); font-weight:700;}
.option.opt-wrong{background:#fee2e2; border-color:var(--wrong);}

.check-row{display:flex; gap:10px; justify-content:center; margin:22px 0 10px; flex-wrap:wrap;}
.btn{border:none; padding:11px 24px; border-radius:14px; font-weight:700; font-size:14.5px; cursor:pointer; transition:transform .15s;}
.btn:hover{transform:translateY(-2px) scale(1.02);}
.btn-primary{background:linear-gradient(90deg,var(--green-4),#0d9488); color:#fff; box-shadow:0 4px 12px rgba(63,168,120,0.35);}
.btn-secondary{background:#fff; color:var(--green-5); border:2px solid var(--green-3);}

.result-box{text-align:center; font-size:16.5px; font-weight:700; padding:14px; border-radius:14px; margin-top:16px; display:none;}
.result-good{background:#f0fdf4; color:#15803d; display:block;}
.result-mid{background:#fefce8; color:#854d0e; display:block;}
.result-low{background:#fef2f2; color:#be123c; display:block;}

/* ---- history ---- */
.history-box{background:#fff; border:2px solid var(--green-2); border-radius:16px; padding:14px 18px; margin-top:14px; display:none;}
.history-box.show{display:block;}
.history-box .title{font-weight:700; color:var(--green-5); margin-bottom:8px; font-size:14px;}
.history-row{display:flex; justify-content:space-between; font-size:12.5px; color:#276749; padding:5px 0; border-bottom:1px dashed var(--green-2);}
.history-row:last-child{border-bottom:none;}

/* ---- correction section ---- */
.instruction-box{
  background:#fff7ed; border:2px solid #fdba74; border-radius:16px; padding:14px 18px; margin-bottom:18px; font-size:13.5px; color:#9a3412; line-height:1.7;
}
.instruction-box b{color:#c2410c;}
.wrong-card{
  background:#fff; border:2px solid #fecaca; border-left:6px solid var(--wrong);
  border-radius:14px; padding:13px 16px; margin-bottom:12px; font-size:13.5px; line-height:1.8;
}
.wrong-card .field{margin-bottom:4px;}
.wrong-card .field b{color:var(--green-dark); margin-right:4px;}
.wrong-card .wrong-ans{color:#be123c; font-weight:700;}
.wrong-card .correct-ans{color:#15803d; font-weight:700;}
.empty-msg{text-align:center; color:#6b7280; font-size:14px; padding:20px;}

.footer-note{text-align:center; color:#3fa878; font-size:12.5px; margin-top:28px; opacity:0.85;}
</style>
</head>
<body>

<div class="floaty f1">🌿</div>
<div class="floaty f2">🍃</div>
<div class="floaty f3">🌱</div>
<div class="floaty f4">🌳</div>
<div class="floaty f5">🍀</div>
<div class="floaty f6">🌾</div>
<div class="floaty f7">🌼</div>

<div class="wrap">
  <header>
    <h1>🌿 Verbs of Liking - Ôn Tập 🌿</h1>
    <p>Động từ chỉ sở thích: lý thuyết + luyện tập chủ động</p>
  </header>

  <div class="theory-box">
    <span class="title">📌 Cách ôn tập này giúp nhớ lâu hơn nhờ:</span>
    • <b>Hình ảnh hoá (dual coding):</b> Thang đo mức độ yêu ghét được vẽ thành bậc thang màu sắc, dễ hình dung hơn bảng chữ.<br>
    • <b>Phân nhóm theo cấu trúc ngữ pháp (chunking):</b> Động từ được chia theo cấu trúc đi kèm (chỉ Ving / Ving hoặc to-Vinf) thay vì học thuộc lòng từng từ riêng lẻ.<br>
    • <b>Hồi tưởng chủ động (active recall):</b> Có phần tự kiểm tra lý thuyết trước khi làm bài tập, và bài tập không hiện đáp án cho đến khi nộp bài.<br>
    • <b>Phản hồi có giải thích (elaborative feedback):</b> Mỗi câu đều có lý giải ngữ pháp cụ thể — hiểu "vì sao" giúp nhớ lâu hơn là chỉ biết đáp án.<br>
    • <b>Sửa lỗi có chủ đích (error correction):</b> Sau khi làm bài, các câu sai sẽ được liệt kê riêng để em chép lại và tự sửa — đây là bước quan trọng nhất để không lặp lại lỗi cũ.
  </div>

  <div class="tabs">
    <button class="tab-btn active" onclick="showTab('theory')">📖 Lý thuyết</button>
    <button class="tab-btn" onclick="showTab('ex1')">✍️ Bài tập 1</button>
    <button class="tab-btn" onclick="showTab('ex2')">📝 Bài tập 2</button>
    <button class="tab-btn" onclick="showTab('fix')">🔍 Sửa lỗi & Điểm số</button>
  </div>

  <!-- ================= THEORY TAB ================= -->
  <div id="theory" class="panel active">
    <div class="section-title">1. Thang đo mức độ yêu thích</div>
    <div class="section-sub">Từ yêu thích nhất (trên) đến ghét nhất (dưới)</div>
    <div class="ladder">
      <div class="rung r1"><span class="label">😍 Adore — say mê</span><div class="bar-wrap"><div class="bar"></div></div></div>
      <div class="rung r2"><span class="label">❤️ Love — yêu</span><div class="bar-wrap"><div class="bar"></div></div></div>
      <div class="rung r3"><span class="label">🙂 Like / Enjoy / Fancy — thích</span><div class="bar-wrap"><div class="bar"></div></div></div>
      <div class="rung r4"><span class="label">😐 Don't mind — không phiền</span><div class="bar-wrap"><div class="bar"></div></div></div>
      <div class="rung r5"><span class="label">🙁 Dislike / Don't like — không thích</span><div class="bar-wrap"><div class="bar"></div></div></div>
      <div class="rung r6"><span class="label">😠 Hate — ghét</span><div class="bar-wrap"><div class="bar"></div></div></div>
      <div class="rung r7"><span class="label">🤢 Detest — ghét cay ghét đắng</span><div class="bar-wrap"><div class="bar"></div></div></div>
    </div>

    <div class="section-title">2. Nhóm theo cấu trúc ngữ pháp</div>
    <div class="section-sub">Chia nhóm để nhớ nhanh hơn thay vì học thuộc từng từ</div>

    <div class="chunk-card">
      <h3>🌱 Nhóm 1 — CHỈ theo sau bởi Ving</h3>
      <div class="verb-chip">Adore</div><div class="verb-chip">Enjoy</div><div class="verb-chip">Fancy</div>
      <div class="verb-chip">Don't mind</div><div class="verb-chip">Detest</div><div class="verb-chip">Dislike</div>
      <div class="example-row"><b>Ex:</b> My sister adores <b>dancing</b>. / I don't mind <b>cleaning</b>. / I detest <b>staying</b> at home alone.</div>
    </div>

    <div class="chunk-card">
      <h3>🌳 Nhóm 2 — Ving HOẶC to-Vinf (nghĩa không đổi nhiều)</h3>
      <div class="verb-chip">Like</div><div class="verb-chip">Love</div><div class="verb-chip">Hate</div><div class="verb-chip">Prefer</div>
      <div class="example-row"><b>Ex:</b> He likes <b>reading</b> books / He likes <b>to read</b> books.<br>I prefer <b>going</b> to the cinema / I prefer <b>to go</b> to the cinema.</div>
    </div>

    <div class="chunk-card">
      <h3>🍀 Lưu ý đặc biệt</h3>
      <div class="example-row">"<b>Would like</b>" luôn theo sau bởi <b>to-Vinf</b> (không dùng Ving): I'd like <b>to go</b> out tonight.</div>
      <div class="example-row">"<b>Prefer... to...</b>": prefer + Ving + to + Ving: I prefer <b>making</b> crafts to <b>drawing</b> a picture.</div>
      <div class="example-row">"<b>Stop</b>" + Ving = dừng hẳn hành động; "stop + to V" = dừng lại ĐỂ làm việc khác (nghĩa khác hẳn).</div>
    </div>

    <div class="section-title">3. Cách diễn đạt khác thay vì lặp "I like/I love"</div>
    <div class="section-sub">Người bản ngữ hay dùng — tất cả đều + Ving</div>

    <div class="expr-card">
      <div class="expr">be quite into + Ving/N</div>
      <div class="expr-meaning">thích làm gì / cái gì</div>
      <div class="expr-ex">I am quite into playing football.</div>
    </div>
    <div class="expr-card">
      <div class="expr">be a big fan of + Ving/N</div>
      <div class="expr-meaning">là fan hâm mộ của</div>
      <div class="expr-ex">I am a big fan of horror movies.</div>
    </div>
    <div class="expr-card">
      <div class="expr">be interested in + Ving</div>
      <div class="expr-meaning">quan tâm, yêu thích làm gì</div>
      <div class="expr-ex">I am interested in taking photos.</div>
    </div>
    <div class="expr-card">
      <div class="expr">be addicted to + Ving</div>
      <div class="expr-meaning">nghiện, say mê</div>
      <div class="expr-ex">He is addicted to playing computer games.</div>
    </div>
    <div class="expr-card">
      <div class="expr">be hooked on + Ving/N</div>
      <div class="expr-meaning">bị mê hoặc bởi</div>
      <div class="expr-ex">She is hooked on going shopping.</div>
    </div>
    <div class="expr-card">
      <div class="expr">be keen on + Ving/N</div>
      <div class="expr-meaning">say mê, yêu thích</div>
      <div class="expr-ex">She is keen on doing DIY.</div>
    </div>

    <div class="section-title">4. Tự kiểm tra nhanh trước khi làm bài</div>
    <div class="section-sub">Xếp các động từ sau vào đúng nhóm ngữ pháp (không xem lại phần trên nhé!)</div>
    <div class="cat-grid" id="theoryCatGrid"></div>
    <div class="check-row">
      <button class="btn btn-primary" onclick="checkTheoryCat()">✅ Kiểm tra</button>
      <button class="btn btn-secondary" onclick="resetTheoryCat()">🔄 Làm lại</button>
    </div>
    <div id="result-theorycat" class="result-box"></div>
  </div>

  <!-- ================= EXERCISE 1 TAB ================= -->
  <div id="ex1" class="panel">
    <div class="section-title">✍️ Bài tập 1 — Chia đúng dạng động từ trong ngoặc</div>
    <div class="section-sub">Đáp án và giải thích sẽ hiện ra sau khi nộp bài</div>

    <div class="sentence-card" data-original="My mother likes (cook) ______ when she is free." data-explain="&quot;Like&quot; thuộc nhóm 2 (Ving hoặc to-Vinf) — cả &quot;cooking&quot; và &quot;to cook&quot; đều đúng.">
      <span class="num">1.</span>My mother likes (cook) <input class="blank-input" id="e1_1" data-answer="cooking|to cook"> when she is free.
      <div class="explain-box" id="ex_e1_1"></div>
    </div>

    <div class="sentence-card" data-original="I am a little busy. Would you mind (wait) ______ a little longer?" data-explain="&quot;Mind&quot; luôn theo sau bởi Ving (không dùng to-Vinf).">
      <span class="num">2.</span>I am a little busy. Would you mind (wait) <input class="blank-input" id="e1_2" data-answer="waiting"> a little longer?
      <div class="explain-box" id="ex_e1_2"></div>
    </div>

    <div class="sentence-card" data-original="I have enjoyed (meet) ______ you. Hope (see) ______ you again soon." data-explain="&quot;Enjoy&quot; chỉ theo sau bởi Ving → meeting. &quot;Hope&quot; là động từ chỉ theo sau bởi to-Vinf → to see.">
      <span class="num">3.</span>I have enjoyed (meet) <input class="blank-input" id="e1_3a" data-answer="meeting"> you. Hope (see) <input class="blank-input" id="e1_3b" data-answer="to see"> you again soon.
      <div class="explain-box" id="ex_e1_3"></div>
    </div>

    <div class="sentence-card" data-original="Linda wants (learn) ______ Vietnamese because she is interested in (visit) ______ Viet Nam." data-explain="&quot;Want&quot; theo sau bởi to-Vinf → to learn. &quot;Be interested in&quot; theo sau bởi Ving → visiting.">
      <span class="num">4.</span>Linda wants (learn) <input class="blank-input" id="e1_4a" data-answer="to learn"> Vietnamese because she is interested in (visit) <input class="blank-input" id="e1_4b" data-answer="visiting"> Viet Nam.
      <div class="explain-box" id="ex_e1_4"></div>
    </div>

    <div class="sentence-card" data-original="Tonight I'd like (go) ______ out, but I have to do my homework." data-explain="&quot;Would like&quot; luôn theo sau bởi to-Vinf, không dùng Ving.">
      <span class="num">5.</span>Tonight I'd like (go) <input class="blank-input" id="e1_5" data-answer="to go"> out, but I have to do my homework.
      <div class="explain-box" id="ex_e1_5"></div>
    </div>

    <div class="sentence-card" data-original="My brother enjoys (visit) ______ the zoo." data-explain="&quot;Enjoy&quot; chỉ theo sau bởi Ving.">
      <span class="num">6.</span>My brother enjoys (visit) <input class="blank-input" id="e1_6" data-answer="visiting"> the zoo.
      <div class="explain-box" id="ex_e1_6"></div>
    </div>

    <div class="sentence-card" data-original="I hate (tell) ______ lies because it's very bad." data-explain="&quot;Hate&quot; thuộc nhóm 2, cả &quot;telling&quot; và &quot;to tell&quot; đều đúng.">
      <span class="num">7.</span>I hate (tell) <input class="blank-input" id="e1_7" data-answer="telling|to tell"> lies because it's very bad.
      <div class="explain-box" id="ex_e1_7"></div>
    </div>

    <div class="sentence-card" data-original="Mobile games are great, but I don't like (play) ______ them for too long." data-explain="&quot;Like&quot; thuộc nhóm 2, cả &quot;playing&quot; và &quot;to play&quot; đều đúng.">
      <span class="num">8.</span>Mobile games are great, but I don't like (play) <input class="blank-input" id="e1_8" data-answer="playing|to play"> them for too long.
      <div class="explain-box" id="ex_e1_8"></div>
    </div>

    <div class="sentence-card" data-original="He started (surf) ______ the net hours ago. Has he stopped (surf) ______ yet?" data-explain="&quot;Start&quot; cho phép cả Ving/to-Vinf → surfing (hoặc to surf). Nhưng &quot;stop&quot; + Ving nghĩa là DỪNG HẲN hành động đó → stopped surfing (khác với &quot;stop to surf&quot; = dừng lại để lướt sóng).">
      <span class="num">9.</span>He started (surf) <input class="blank-input" id="e1_9a" data-answer="surfing|to surf"> the net hours ago. Has he stopped (surf) <input class="blank-input" id="e1_9b" data-answer="surfing"> yet?
      <div class="explain-box" id="ex_e1_9"></div>
    </div>

    <div class="sentence-card" data-original="John detests (drink) ______ beer." data-explain="&quot;Detest&quot; chỉ theo sau bởi Ving.">
      <span class="num">10.</span>John detests (drink) <input class="blank-input" id="e1_10" data-answer="drinking"> beer.
      <div class="explain-box" id="ex_e1_10"></div>
    </div>

    <div class="sentence-card" data-original="Do you like (listen) ______ to music?" data-explain="&quot;Like&quot; thuộc nhóm 2, cả &quot;listening&quot; và &quot;to listen&quot; đều đúng.">
      <span class="num">11.</span>Do you like (listen) <input class="blank-input" id="e1_11" data-answer="listening|to listen"> to music?
      <div class="explain-box" id="ex_e1_11"></div>
    </div>

    <div class="sentence-card" data-original="Does Anna fancy (watch) ______ horrible movies?" data-explain="&quot;Fancy&quot; chỉ theo sau bởi Ving.">
      <span class="num">12.</span>Does Anna fancy (watch) <input class="blank-input" id="e1_12" data-answer="watching"> horrible movies?
      <div class="explain-box" id="ex_e1_12"></div>
    </div>

    <div class="sentence-card" data-original="I prefer (make) ______ crafts to (draw) ______ a picture." data-explain="Cấu trúc cố định: prefer + Ving + to + Ving → making ... to drawing.">
      <span class="num">13.</span>I prefer (make) <input class="blank-input" id="e1_13a" data-answer="making"> crafts to (draw) <input class="blank-input" id="e1_13b" data-answer="drawing"> a picture.
      <div class="explain-box" id="ex_e1_13"></div>
    </div>

    <div class="sentence-card" data-original="Kate loves (hang out) ______ with her friends on her birthday." data-explain="&quot;Love&quot; thuộc nhóm 2, cả &quot;hanging out&quot; và &quot;to hang out&quot; đều đúng.">
      <span class="num">14.</span>Kate loves (hang out) <input class="blank-input" id="e1_14" data-answer="hanging out|to hang out"> with her friends on her birthday.
      <div class="explain-box" id="ex_e1_14"></div>
    </div>

    <div class="sentence-card" data-original="I detest (eat) ______ fish." data-explain="&quot;Detest&quot; chỉ theo sau bởi Ving.">
      <span class="num">15.</span>I detest (eat) <input class="blank-input" id="e1_15" data-answer="eating"> fish.
      <div class="explain-box" id="ex_e1_15"></div>
    </div>

    <div class="check-row">
      <button class="btn btn-primary" onclick="submitEx1()">📤 Nộp bài tập 1</button>
      <button class="btn btn-secondary" onclick="resetEx1()">🔄 Làm lại</button>
    </div>
    <div id="result-ex1" class="result-box"></div>
  </div>

  <!-- ================= EXERCISE 2 TAB ================= -->
  <div id="ex2" class="panel">
    <div class="section-title">📝 Bài tập 2 — Chọn đáp án đúng (A, B, C, D)</div>
    <div class="section-sub">Đáp án và giải thích sẽ hiện ra sau khi nộp bài</div>
    <div id="mcqContainer"></div>

    <div class="check-row">
      <button class="btn btn-primary" onclick="submitEx2()">📤 Nộp bài tập 2</button>
      <button class="btn btn-secondary" onclick="resetEx2()">🔄 Làm lại</button>
    </div>
    <div id="result-ex2" class="result-box"></div>
  </div>

  <!-- ================= FIX TAB ================= -->
  <div id="fix" class="panel">
    <div class="section-title">🔍 Sửa lỗi & Điểm số</div>
    <div class="instruction-box">
      📋 <b>Yêu cầu:</b> Với mỗi câu sai bên dưới, hãy chép lại vào vở của em theo đúng 4 phần: <b>(1) Đề bài</b>, <b>(2) Đáp án sai em đã chọn</b>, <b>(3) Đáp án đúng</b>, và <b>(4) Lý giải vì sao</b>. Việc tự tay chép lại và phân tích lỗi sai giúp em nhớ lâu hơn rất nhiều so với chỉ đọc qua đáp án.
    </div>
    <div id="wrongList"><div class="empty-msg">Chưa có dữ liệu — hãy làm và nộp Bài tập 1 và Bài tập 2 trước nhé!</div></div>

    <div class="history-box" id="historyBox">
      <div class="title">📅 Lịch sử ôn tập (quay lại sau 1-2 ngày để nhớ lâu hơn!)</div>
      <div id="historyList"></div>
    </div>
  </div>

  <div class="footer-note">🌿 Hiểu lý thuyết + luyện tập chủ động + sửa lỗi kỹ càng = nhớ lâu, làm bài chắc chắn hơn! 🌿</div>
</div>

<script>
function showTab(id){
  document.querySelectorAll('.panel').forEach(p=>p.classList.remove('active'));
  document.querySelectorAll('.tab-btn').forEach(b=>b.classList.remove('active'));
  document.getElementById(id).classList.add('active');
  const idx = ['theory','ex1','ex2','fix'].indexOf(id);
  document.querySelectorAll('.tab-btn')[idx].classList.add('active');
}

/* ============ THEORY MINI CHECK ============ */
const theoryVerbs = [
  {w:'adore', cat:'only'}, {w:'like', cat:'both'}, {w:'love', cat:'both'},
  {w:'detest', cat:'only'}, {w:'prefer', cat:'both'}, {w:'enjoy', cat:'only'},
  {w:'fancy', cat:'only'}, {w:'hate', cat:'both'}, {w:"don't mind", cat:'only'}
];
function shuffle(arr){
  const a = arr.slice();
  for(let i=a.length-1;i>0;i--){ const j=Math.floor(Math.random()*(i+1)); [a[i],a[j]]=[a[j],a[i]]; }
  return a;
}
const shuffledTheory = shuffle(theoryVerbs);
const theoryGrid = document.getElementById('theoryCatGrid');
shuffledTheory.forEach((item, idx)=>{
  const div = document.createElement('div');
  div.className = 'cat-item';
  div.setAttribute('data-correct', item.cat);
  div.innerHTML = `<span>${item.w}</span>
    <select id="tcat${idx}">
      <option value="">-- chọn --</option>
      <option value="only">🌱 Chỉ Ving</option>
      <option value="both">🌳 Ving/to-V</option>
    </select>`;
  theoryGrid.appendChild(div);
});
function checkTheoryCat(){
  const items = document.querySelectorAll('#theoryCatGrid .cat-item');
  let correct = 0;
  items.forEach(item=>{
    const sel = item.querySelector('select');
    const correctVal = item.getAttribute('data-correct');
    item.classList.remove('correct','wrong');
    if(sel.value === correctVal){ item.classList.add('correct'); correct++; }
    else if(sel.value !== ''){ item.classList.add('wrong'); }
  });
  showResult('result-theorycat', correct, items.length, false);
}
function resetTheoryCat(){
  document.querySelectorAll('#theoryCatGrid select').forEach(s=>s.value='');
  document.querySelectorAll('#theoryCatGrid .cat-item').forEach(i=>i.classList.remove('correct','wrong'));
  document.getElementById('result-theorycat').classList.remove('result-good','result-mid','result-low');
  document.getElementById('result-theorycat').innerHTML='';
}

/* ============ GENERIC HELPERS ============ */
function normalize(str){ return str.trim().toLowerCase().replace(/\s+/g,' ').trim(); }

function showResult(boxId, correct, total, saveHistory, sourceLabel){
  const box = document.getElementById(boxId);
  box.classList.remove('result-good','result-mid','result-low');
  const ratio = total>0 ? correct/total : 0;
  let cls, msg, emoji;
  if(ratio === 1){ cls='result-good'; emoji='🎉🌟'; msg='Xuất sắc! Em nắm chắc ngữ pháp rồi!'; }
  else if(ratio >= 0.7){ cls='result-mid'; emoji='👏😊'; msg='Khá tốt! Xem phần Sửa lỗi để hoàn thiện nhé!'; }
  else{ cls='result-low'; emoji='💪📖'; msg='Chưa sao! Xem lại Lý thuyết và mục Sửa lỗi rồi thử lại nha!'; }
  box.classList.add(cls);
  box.innerHTML = `${emoji} Đúng ${correct}/${total} — ${msg}`;

  if(saveHistory){
    try{
      let history = JSON.parse(localStorage.getItem('liking_verbs_history') || '[]');
      const now = new Date();
      history.push({date: now.toLocaleDateString('vi-VN') + ' ' + now.toLocaleTimeString('vi-VN',{hour:'2-digit',minute:'2-digit'}), correct, total, label:sourceLabel});
      if(history.length > 10) history = history.slice(history.length-10);
      localStorage.setItem('liking_verbs_history', JSON.stringify(history));
      renderHistory();
    }catch(e){}
  }
}

function renderHistory(){
  try{
    const history = JSON.parse(localStorage.getItem('liking_verbs_history') || '[]');
    if(history.length === 0) return;
    const box = document.getElementById('historyBox');
    const list = document.getElementById('historyList');
    list.innerHTML = '';
    history.slice().reverse().forEach(h=>{
      const row = document.createElement('div');
      row.className = 'history-row';
      row.innerHTML = `<span>${h.date} ${h.label?('— '+h.label):''}</span><span>${h.correct}/${h.total} điểm</span>`;
      list.appendChild(row);
    });
    box.classList.add('show');
  }catch(e){}
}

let wrongItems = { ex1: [], ex2: [] };

function renderWrongList(){
  const container = document.getElementById('wrongList');
  const all = [...wrongItems.ex1, ...wrongItems.ex2];
  if(all.length === 0){
    container.innerHTML = '<div class="empty-msg">🎉 Không có câu sai nào được ghi nhận (hoặc em chưa nộp bài) — tuyệt vời!</div>';
    return;
  }
  container.innerHTML = '';
  all.forEach((item, i)=>{
    const div = document.createElement('div');
    div.className = 'wrong-card';
    div.innerHTML = `
      <div class="field"><b>${i+1}. Đề bài:</b> ${item.original}</div>
      <div class="field"><b>Đáp án sai của em:</b> <span class="wrong-ans">${item.wrongAnswer || '(bỏ trống)'}</span></div>
      <div class="field"><b>Đáp án đúng:</b> <span class="correct-ans">${item.correctAnswer}</span></div>
      <div class="field"><b>Lý giải:</b> ${item.explanation}</div>
    `;
    container.appendChild(div);
  });
}

/* ============ EXERCISE 1 ============ */
function submitEx1(){
  const cards = document.querySelectorAll('#ex1 .sentence-card');
  let correct = 0, total = 0;
  wrongItems.ex1 = [];
  cards.forEach(card=>{
    const inputs = card.querySelectorAll('.blank-input');
    let cardWrong = false;
    let wrongParts = [];
    let correctParts = [];
    inputs.forEach(inp=>{
      total++;
      const accepted = inp.getAttribute('data-answer').split('|').map(normalize);
      const given = normalize(inp.value);
      inp.classList.remove('correct','wrong');
      if(accepted.includes(given)){
        inp.classList.add('correct'); correct++;
      } else {
        inp.classList.add('wrong'); cardWrong = true;
        wrongParts.push(inp.value || '(bỏ trống)');
      }
      correctParts.push(accepted[0]);
    });
    const explainEl = card.querySelector('.explain-box');
    explainEl.innerHTML = card.getAttribute('data-explain');
    explainEl.style.display = 'block';
    if(cardWrong){
      wrongItems.ex1.push({
        original: card.getAttribute('data-original'),
        wrongAnswer: wrongParts.join(' / '),
        correctAnswer: correctParts.join(' / '),
        explanation: card.getAttribute('data-explain')
      });
    }
  });
  showResult('result-ex1', correct, total, true, 'Bài tập 1');
  renderWrongList();
}
function resetEx1(){
  document.querySelectorAll('#ex1 .blank-input').forEach(inp=>{ inp.value=''; inp.classList.remove('correct','wrong'); });
  document.querySelectorAll('#ex1 .explain-box').forEach(e=>{ e.style.display='none'; });
  document.getElementById('result-ex1').classList.remove('result-good','result-mid','result-low');
  document.getElementById('result-ex1').innerHTML='';
  wrongItems.ex1 = [];
  renderWrongList();
}

/* ============ EXERCISE 2 (MCQ) ============ */
const mcqData = [
  {q:"Does she fancy _____ a book to the younger children?", opts:["reads","reading","to read","read"], correct:1, explain:"\"Fancy\" chỉ theo sau bởi Ving → reading."},
  {q:"They enjoy _____ on Sundays.", opts:["garden","gardening","gardened","gardens"], correct:1, explain:"\"Enjoy\" chỉ theo sau bởi Ving → gardening."},
  {q:"They love _____ with their friends.", opts:["eating out","ate out","having eaten","to eating out"], correct:0, explain:"\"Love\" cho phép Ving/to-Vinf, nhưng \"to eating out\" sai cấu trúc (to + V-inf, không phải to + Ving) → chọn dạng Ving đúng: eating out."},
  {q:"I prefer _____ people.", opts:["text","texting","texted","texts"], correct:1, explain:"\"Prefer\" (sở thích chung, không so sánh) + Ving → texting."},
  {q:"They detest _____ so early in the morning.", opts:["getting up","get up","to get up","gets up"], correct:0, explain:"\"Detest\" chỉ theo sau bởi Ving → getting up."},
  {q:"How much time do you spend _____ TV every day?", opts:["watch","to watch","watching","in watching"], correct:2, explain:"Cấu trúc cố định \"spend time + Ving\" → watching."},
  {q:"I'd hate _____ the exams, so I'm doing my best.", opts:["failing","to fail","fail","failed"], correct:1, explain:"\"Hate\" cho phép cả Ving/to-Vinf; với một tình huống cụ thể (kỳ thi sắp tới), to-Vinf thường được dùng để nhấn mạnh việc cụ thể → to fail."},
  {q:"I always enjoy _____ to my grandfather. He always tells me great stories.", opts:["to talk","to talking","talking","talk"], correct:2, explain:"\"Enjoy\" chỉ theo sau bởi Ving → talking."},
  {q:"Could you help me _____ the kitchen? It's a real mess!", opts:["tidy","tidied","tidying","on tidying"], correct:0, explain:"Cấu trúc \"help sb (to) V\" dùng động từ nguyên mẫu (có hoặc không \"to\") → tidy."},
  {q:"Steven dislikes _____, so he usually takes a bus to work.", opts:["drive","to be driven","be driven","driving"], correct:3, explain:"\"Dislike\" chỉ theo sau bởi Ving; ngữ cảnh nói về việc tự lái xe → driving."},
  {q:"Jane prefers _____ an instrument to listening to music.", opts:["playing","play","to play","played"], correct:0, explain:"Cấu trúc \"prefer + Ving + to + Ving\" → playing ... to listening."},
  {q:"Marlene can't wait _____ to the beach again.", opts:["to go","going","for going","go"], correct:0, explain:"Cụm cố định \"can't wait\" luôn theo sau bởi to-Vinf → to go."},
  {q:"I really regret _____ this computer - It's useless.", opts:["buy","to buy","buying","for buying"], correct:2, explain:"\"Regret + Ving\" dùng khi hối tiếc về một việc đã làm trong quá khứ → buying."},
  {q:"Your child needs _____ some weight. Tell him _____ less junk food and more exercise.", opts:["to lose - eat","to lose - to eat","losing - to eat","losing - eat"], correct:1, explain:"\"Need\" + to-Vinf → to lose. \"Tell sb + to-Vinf\" → to eat."},
  {q:"I would love _____ to your party! Thank you for inviting me.", opts:["come","coming","to come","came"], correct:2, explain:"\"Would love\" luôn theo sau bởi to-Vinf → to come."},
  {q:"Mai enjoys _____ to music, especially pop music in her free time.", opts:["hearing","playing","listening","talking"], correct:2, explain:"\"Enjoy\" + Ving, và về nghĩa \"nghe nhạc\" dùng \"listening to music\" → listening."},
  {q:"My grandparents love _____ very much. There are a lot of beautiful flowers and fresh vegetables in their garden.", opts:["doing garden","doing gardening","do gardening","to do garden"], correct:1, explain:"\"Love\" + Ving, và cụm đúng là \"do gardening\" (làm vườn) → doing gardening."},
  {q:"You should avoid _____ too much TV. It's not good for your eyes.", opts:["seeing","looking","watching","glancing"], correct:2, explain:"\"Avoid\" chỉ theo sau bởi Ving, và từ đúng nghĩa với TV là \"watching\"."},
  {q:"Nga likes _____ with her close friend on Saturday evenings.", opts:["window shop","window to shop","window shops","window shopping"], correct:3, explain:"\"Like\" + Ving, và cụm từ đúng là \"window shopping\" (đi ngắm cửa hàng) → window shopping."},
  {q:"Lan used to love _____ in front of the computer for hours but now she doesn't. She takes part in a judo club.", opts:["using","sitting","doing","having"], correct:1, explain:"\"Love\" + Ving, và động từ đúng nghĩa \"ngồi trước máy tính\" là \"sitting\"."}
];

const mcqContainer = document.getElementById('mcqContainer');
const letters = ['A','B','C','D'];
mcqData.forEach((item, i)=>{
  const card = document.createElement('div');
  card.className = 'q-card';
  card.setAttribute('data-correct', item.correct);
  card.setAttribute('data-explain', item.explain);
  card.setAttribute('data-question', item.q);
  let optionsHtml = '';
  item.opts.forEach((opt, j)=>{
    optionsHtml += `<label class="option"><input type="radio" name="mcq${i}" value="${j}">${letters[j]}. ${opt}</label>`;
  });
  card.innerHTML = `<div class="q-text">${i+1}. ${item.q}</div><div class="options">${optionsHtml}</div><div class="explain-box" id="ex_mcq${i}"></div>`;
  mcqContainer.appendChild(card);
});

function submitEx2(){
  const cards = document.querySelectorAll('#ex2 .q-card');
  let correct = 0;
  wrongItems.ex2 = [];
  cards.forEach((card, i)=>{
    const correctVal = parseInt(card.getAttribute('data-correct'));
    const selected = card.querySelector('input[type=radio]:checked');
    card.querySelectorAll('.option').forEach((opt, j)=>{
      opt.classList.remove('opt-correct','opt-wrong');
      if(j === correctVal) opt.classList.add('opt-correct');
    });
    const explainEl = card.querySelector('.explain-box');
    explainEl.innerHTML = '<b>Giải thích:</b> ' + card.getAttribute('data-explain');
    explainEl.style.display = 'block';

    if(selected){
      const selVal = parseInt(selected.value);
      if(selVal === correctVal){ correct++; }
      else{
        selected.closest('.option').classList.add('opt-wrong');
        wrongItems.ex2.push({
          original: card.getAttribute('data-question'),
          wrongAnswer: letters[selVal] + '. ' + mcqData[i].opts[selVal],
          correctAnswer: letters[correctVal] + '. ' + mcqData[i].opts[correctVal],
          explanation: card.getAttribute('data-explain')
        });
      }
    } else {
      wrongItems.ex2.push({
        original: card.getAttribute('data-question'),
        wrongAnswer: '(chưa chọn đáp án)',
        correctAnswer: letters[correctVal] + '. ' + mcqData[i].opts[correctVal],
        explanation: card.getAttribute('data-explain')
      });
    }
  });
  showResult('result-ex2', correct, cards.length, true, 'Bài tập 2');
  renderWrongList();
}
function resetEx2(){
  document.querySelectorAll('#ex2 input[type=radio]').forEach(r=>r.checked=false);
  document.querySelectorAll('#ex2 .option').forEach(o=>o.classList.remove('opt-correct','opt-wrong'));
  document.querySelectorAll('#ex2 .explain-box').forEach(e=>{ e.style.display='none'; });
  document.getElementById('result-ex2').classList.remove('result-good','result-mid','result-low');
  document.getElementById('result-ex2').innerHTML='';
  wrongItems.ex2 = [];
  renderWrongList();
}

renderWrongList();
renderHistory();
</script>

</body>
</html>
