---
name: zog-code-video
description: Turns a phone screen recording of the ZOG Projects website into a 16:9 "code + app" video (left - the phone with the recording, right - the site's REAL source code typing itself in sync with every tap, swipe, scroll, shake). Use when Bilolbek sends a screen recording (mp4) of his site and asks for an Instagram/YouTube code-demo video, "код + барнома" видео, "запис экрана + код".
---

# ZOG code-video skill

Goal: from ONE screen recording (mp4, portrait phone) of the website make ONE 1920x1080 mp4:
- **left**: the recording inside a phone frame (rounded mask + bezel + glow background, "ZOG Projects" title);
- **right**: a dark code editor (VS Code look, line numbers, syntax colors, blinking caret). At every action in the recording (tap, scene change, swipe, scroll, phone shake...) the editor opens the **real code that does exactly that** and types it out.

Language: talk to the user in **Uzbek Cyrillic** (his rule). Chip labels over the editor are in **Tajik Cyrillic** (short, ~40 chars). Never invent code: every shown line must come from a real file of the site repo.

The user's recording is too big for the normal chat, so he sends it in THIS (Claude Code) chat. File limits are not a problem here.

## Inputs
1. The recording (mp4/mov), path given by the user.
2. The site repo: `jack07lion-a11y/zog_projects.tj` (clone it if it is not present: `git clone https://github.com/jack07lion-a11y/zog_projects.tj`). Code is plain HTML/CSS/JS; no build.
3. Optional: music/voice. If the recording has audio it is kept (`-map 1:a?`).

## Tools needed
`ffmpeg`, `ffprobe`, `node` + `playwright` (Chromium), `python3` + `Pillow`. Fonts: JetBrains Mono (falls back to DejaVu Sans Mono). Check them first; install what is missing.

## Workflow

### 1. Look at the recording
```bash
ffprobe -v error -show_entries stream=codec_type,width,height,r_frame_rate,duration -of default=nw=1 REC.mp4
mkdir -p look && ffmpeg -v error -y -i REC.mp4 -vf "fps=2,scale=270:-1" look/f%03d.png
```
Make contact sheets (PIL, 8 columns) and READ them. Write an **event list** with times in seconds, e.g.
`0.0 home with 3 hands | 3.4 tap on the Dev tile | 4.6 keyboard rises | 6.8 zoom to keys | 9.2 key pressed, text typing | 12.4 Delete pressed | 14 back to home`.
Refine exact tap moments with a denser pass (`fps=10`) around each event. Taps are usually visible as a finger/pointer or as the first visual change. If the recording is long, ask for a shorter cut or use only the best 20-40 s (`-ss/-t`).

### 2. Map events to REAL code (cues)
Create `cues.json`: array of `{"t": ms, "label": "Тожикӣ изоҳ", "file": "path in repo", "anchor": "unique text of the first line", "n": lines (<= 24)}` (use `"from": lineNumber` instead of `anchor` if needed; optional `"cpm"` = ms per char, `"dur"` = typing ms). `t` = the moment of the action in the recording (ms from the video start). Typing speed adapts automatically so a snippet finishes before the next cue.

Suggested mapping (anchors exist in the repo; verify with grep, line numbers move):

| Action in recording | File | Anchor |
|---|---|---|
| Tap a hand tile / scene opens | js/core.js | `Z.nav = function (to, opts)` |
| Home hands fly in / tiles hang on strings | js/hands.js | `var K = 36, CD = 2.3` |
| Tile swings (physics) | js/hands.js | `function layout(T)` |
| Shake the phone | js/core.js | `Z.shake = function (now)` |
| Swipe / scroll to go back | js/core.js | `Z.pull = function (root, mover, opts)` |
| Promotion: puppet hand + strings | js/pages/promo.js | `function draw(now, hox, hoy)` |
| Animation: footballer + balls | js/pages/anim.js | `var BALLS = [` |
| Dev: keyboard rises | css/style.css | `@keyframes dkIn` |
| Dev: zoom to keys | css/style.css | `.dkb { transform-origin` |
| Dev: key pressed, text types then opens | js/pages/dev.js | `Босилганда аввал матн терилади` |
| Dev: Delete -> zoom out, keyboard sinks | js/pages/dev.js | `Z.exits.dev = function` |
| Intro / settings | js/content.js | `window.SITE = {` |

Use 3-8 cues for a 20-30 s video. The first cue may start at t=0 with a short intro snippet.

### 3. Build the working folder
Create these files in a work dir (`cv/`) exactly as below (adapt only the PHONE area if the recording is not about 9:19.5; keep the same aspect in `compose.sh`, `mkphone.py` and `code.html`).

#### code.html
```html
<!doctype html><html><head><meta charset="utf-8"><title>code</title>
<style>
*{box-sizing:border-box;margin:0;font-variant-ligatures:none;font-feature-settings:'calt' 0,'liga' 0}
body{width:1920px;height:1080px;overflow:hidden;background:#07060f;font-family:'JetBrains Mono','DejaVu Sans Mono',monospace;position:relative}
.glow{position:absolute;inset:0;background:radial-gradient(700px 600px at 22% 50%,rgba(120,70,255,.38),transparent 70%),radial-gradient(900px 700px at 78% 40%,rgba(255,110,40,.16),transparent 70%),linear-gradient(160deg,#0b0a1a,#05040b)}
.win{position:absolute;left:720px;top:70px;width:1130px;height:940px;border-radius:22px;background:#1a1b26;box-shadow:0 30px 90px rgba(0,0,0,.6),0 0 0 1px rgba(255,255,255,.08);overflow:hidden}
.bar{height:50px;background:#16161e;display:flex;align-items:center;padding:0 18px;gap:10px;border-bottom:1px solid #0e0e14}
.bar i{width:14px;height:14px;border-radius:50%;display:block}
.tab{margin-left:22px;height:36px;padding:0 18px;border-radius:9px 9px 0 0;background:#1a1b26;color:#c0caf5;font-size:17px;display:flex;align-items:center;gap:10px;margin-top:14px}
.tab b{color:#ff9e64;font-weight:700}
.chip{margin-left:auto;font:600 17px 'Inter',system-ui,sans-serif;color:#1a1b26;background:#ffb066;padding:6px 16px;border-radius:999px;transition:opacity .2s}
.body{position:absolute;top:50px;bottom:34px;left:0;right:0;overflow:hidden}
.code{position:absolute;left:0;right:0;top:0;padding:22px 0;transition:none}
.ln{display:flex;height:31px;line-height:31px;font-size:21px;white-space:pre;color:#a9b1d6}
.ln .n{width:76px;flex:none;text-align:right;padding-right:24px;color:#3b4261}
.ln.cur{background:rgba(255,255,255,.04)}.ln.cur .n{color:#7aa2f7}
.k{color:#bb9af7}.s{color:#9ece6a}.c{color:#565f89;font-style:italic}.f{color:#7aa2f7}.m{color:#ff9e64}.p{color:#7dcfff}.o{color:#89ddff}
.caret{display:inline-block;width:11px;height:25px;background:#ffb066;vertical-align:-5px;margin-left:1px}
.status{position:absolute;left:0;right:0;bottom:0;height:34px;background:#7aa2f7;color:#16161e;font:600 15px 'Inter',sans-serif;display:flex;align-items:center;padding:0 18px;gap:26px}
.logo{position:absolute;left:150px;top:22px;width:430px;text-align:center;color:#ffe6c2;font:800 26px 'Inter',sans-serif;letter-spacing:.02em}
.logo span{color:#ff9a2b}
</style></head><body>
<div class="glow"></div>
<div class="logo"><span>ZOG</span> Projects</div>
<div class="win"><div class="bar"><i style="background:#ff5f56"></i><i style="background:#ffbd2e"></i><i style="background:#27c93f"></i><div class="tab" id="tab"></div><div class="chip" id="chip"></div></div>
<div class="body"><div class="code" id="code"></div></div>
<div class="status"><span id="st1"></span><span id="st2"></span><span style="margin-left:auto">UTF-8 &nbsp; JavaScript</span></div></div>
<script src="data.js"></script>
<script>
var KW=/^(var|let|const|function|return|if|else|for|while|new|typeof|this|true|false|null|undefined|in|of|try|catch|throw|break|continue|switch|case|default|window|document)$/;
function esc(s){return s.replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;')}
function hl(t,css){
  var out='',i=0,n=t.length;
  while(i<n){var ch=t[i],m;
    if(css){ if(t.substr(i,2)==='/*'){var e=t.indexOf('*/',i+2);e=e<0?n:e+2;out+='<span class=c>'+esc(t.slice(i,e))+'</span>';i=e;continue}
      if(ch==='.'||ch==='#'||ch==='@'){m=/^[.#@][\w-]+/.exec(t.slice(i));if(m){out+='<span class=f>'+esc(m[0])+'</span>';i+=m[0].length;continue}}
      m=/^[\w-]+(?=\s*:)/.exec(t.slice(i));if(m){out+='<span class=p>'+esc(m[0])+'</span>';i+=m[0].length;continue}
      m=/^-?[\d.]+(px|%|s|ms|deg|vh|vw)?/.exec(t.slice(i));if(m&&/\d/.test(m[0])&&!/\w/.test(t[i-1]||' ')){out+='<span class=m>'+esc(m[0])+'</span>';i+=m[0].length;continue}
      out+=esc(ch);i++;continue}
    if(t.substr(i,2)==='//'||t.substr(i,2)==='/*'){var e2=t.substr(i,2)==='//'?n:(t.indexOf('*/',i+2)<0?n:t.indexOf('*/',i+2)+2);out+='<span class=c>'+esc(t.slice(i,e2))+'</span>';i=e2;continue}
    if(ch==='"'||ch==="'"){var j=i+1;while(j<n&&t[j]!==ch){if(t[j]==='\\')j++;j++}j=Math.min(n,j+1);out+='<span class=s>'+esc(t.slice(i,j))+'</span>';i=j;continue}
    m=/^\d[\d.]*/.exec(t.slice(i));if(m&&!/\w/.test(t[i-1]||' ')){out+='<span class=m>'+m[0]+'</span>';i+=m[0].length;continue}
    m=/^[A-Za-z_$][\w$]*/.exec(t.slice(i));
    if(m){var w=m[0],nx=t[i+w.length],pv=t[i-1];
      if(KW.test(w))out+='<span class=k>'+w+'</span>';
      else if(nx==='(')out+='<span class=f>'+w+'</span>';
      else if(pv==='.')out+='<span class=p>'+w+'</span>';
      else out+=w;
      i+=w.length;continue}
    if(/[=+\-*\/<>!&|?:]/.test(ch)){out+='<span class=o>'+esc(ch)+'</span>';i++;continue}
    out+=esc(ch);i++}
  return out}
var LH=31;
window.renderAt=function(ms){
  var cues=DATA.cues,ci=-1;
  for(var i=0;i<cues.length;i++)if(cues[i].t<=ms)ci=i;
  var tab=document.getElementById('tab'),chip=document.getElementById('chip'),code=document.getElementById('code');
  if(ci<0){tab.innerHTML='';chip.style.opacity=0;code.innerHTML='';return}
  var c=cues[ci],next=cues[ci+1],lines=c.lines;
  tab.innerHTML='<b>●</b> '+c.file;chip.textContent=c.label;chip.style.opacity=1;
  var dur=c.dur||Math.max(600,Math.min((next?next.t-c.t-500:6000),lines.join('\n').length*(c.cpm||22)));
  var total=lines.join('\n').length,typed=Math.floor(total*Math.max(0,Math.min(1,(ms-c.t)/dur)));
  var out='',used=0,last=0;
  for(var k=0;k<lines.length;k++){
    var L=lines[k],part=L.slice(0,Math.max(0,typed-used));
    var started=typed>used||k===0&&typed>=0;
    if(typed<used&&k>0)break;
    var active=(typed-used<=L.length&&typed>=used);
    out+='<div class="ln'+(active&&typed<total?' cur':'')+'"><span class=n>'+(c.start+k)+'</span><span>'+hl(part,c.file.indexOf('.css')>0)+(active&&typed<total&&(Math.floor(ms/450)%2===0)?'<i class=caret></i>':'')+'</span></div>';
    used+=L.length+1;last=k;
  }
  code.innerHTML=out;
  var vis=Math.floor(840/LH),shift=Math.max(0,last+1-vis+2)*LH;
  code.style.transform='translateY('+(-shift)+'px)';
  document.getElementById('st1').textContent='Ln '+(c.start+last)+', Col 1';
  document.getElementById('st2').textContent=c.file;
};
</script></body></html>
```

#### build.js  (cues.json -> data.js with real code lines; edit `repo` path)
```js
// cues.json -> data.js (real code lines from the repo)
const fs=require('fs');const repo='/home/user/zog_projects.tj/';
const cues=JSON.parse(fs.readFileSync(process.argv[2],'utf8'));
const out=cues.map(c=>{
  const L=fs.readFileSync(repo+c.file,'utf8').split('\n');
  let s=c.from!=null?c.from-1:L.findIndex(x=>x.includes(c.anchor));
  if(s<0)throw new Error('anchor not found: '+c.anchor);
  const lines=L.slice(s,s+(c.n||18)).map(x=>x.replace(/\t/g,'  ').slice(0,92));
  return {t:c.t,label:c.label,file:c.file.split('/').pop(),start:s+1,lines,cpm:c.cpm,dur:c.dur};
});
fs.writeFileSync('data.js','var DATA='+JSON.stringify({cues:out})+';');
console.log('cues',out.length,out.map(c=>c.file+':'+c.start).join(' '));
```

#### render.js  (renders the editor background frames at 30 fps)
```js
// node render.js <durationMs> <fps> <outDir>
const {chromium}=require('playwright');const fs=require('fs');
(async()=>{const dur=+process.argv[2],fps=+process.argv[3],out=process.argv[4];fs.mkdirSync(out,{recursive:true});
const b=await chromium.launch();const p=await b.newPage({viewport:{width:1920,height:1080}});
await p.goto('file://'+process.cwd()+'/code.html');await p.waitForTimeout(400);
const n=Math.ceil(dur/1000*fps);
for(let i=0;i<n;i++){await p.evaluate(ms=>renderAt(ms),i*1000/fps);
 await p.screenshot({path:out+'/f'+String(i).padStart(5,'0')+'.jpg',type:'jpeg',quality:92});}
console.log('frames',n);await b.close()})();
```

#### mkphone.py  (rounded mask + bezel; run once)
```python
# phone area: x=150,y=80,w=430,h=920 ; bezel (front) + rounded mask
from PIL import Image,ImageDraw
X,Y,W,H,R=150,80,430,920,58
m=Image.new('L',(W,H),0);ImageDraw.Draw(m).rounded_rectangle((0,0,W-1,H-1),R,fill=255);m.save('mask.png')
S=4;f=Image.new('RGBA',(1920*S//4,1080*S//4),(0,0,0,0))   # 1920x1080
d=ImageDraw.Draw(f)
pad=14
d.rounded_rectangle((X-pad,Y-pad,X+W+pad,Y+H+pad),R+pad,outline=(30,30,40,255),width=pad)
d.rounded_rectangle((X-pad-2,Y-pad-2,X+W+pad+2,Y+H+pad+2),R+pad+2,outline=(110,110,130,255),width=2)
d.rounded_rectangle((X+W//2-62,Y+14,X+W//2+62,Y+44),15,fill=(0,0,0,255))     # dynamic island
f.save('front.png')
```

#### compose.sh  (merges frames + recording + bezel; then `chmod +x compose.sh`)
```bash
#!/bin/bash
# ./compose.sh <recording.mp4> <offsetSec> <out.mp4> <durationSec>
# frames: fr/f%05d.jpg (30 fps); phone area x=150 y=80 w=430 h=920 (see mkphone.py)
REC="$1"; OFF="${2:-0}"; OUT="$3"; DUR="${4:-20}"
ffmpeg -v error -y -framerate 30 -i fr/f%05d.jpg -itsoffset "$OFF" -i "$REC" -loop 1 -framerate 30 -i mask.png -loop 1 -framerate 30 -i front.png \
 -filter_complex "[1:v]fps=30,scale=430:920:force_original_aspect_ratio=increase,crop=430:920,format=rgba[v];[2:v]format=gray[m];[v][m]alphamerge[vm];[0:v][vm]overlay=150:80:shortest=1[a];[a][3:v]overlay=0:0:shortest=1,format=yuv420p[o]" \
 -map "[o]" -map "1:a?" -c:v libx264 -preset medium -crf 19 -c:a aac -b:a 160k -movflags +faststart -t "$DUR" "$OUT"
```

### 4. Run
```bash
cd cv
python3 mkphone.py                                  # mask.png, front.png
node build.js cues.json                              # data.js
node render.js <durationMs> 30 fr                    # fr/f00000.jpg ...  (about 3-6 frames/s)
./compose.sh /path/REC.mp4 <offsetSec> out.mp4 <durationSec>
```
- `durationMs` = recording length in ms (aim for <= 45 s).
- `offsetSec` = sync correction of the recording vs cue times (usually 0 to 0.3; positive delays the recording). Verify by extracting 4-6 frames at the cue times and checking that the right code is on screen at the right action.

### 5. Quality check (always, before sending)
- View 6+ frames across the video (tile them with ffmpeg). The phone recording must fill the frame (no gray areas), code must not be cut at the left, no ligature glyphs (`===` must stay three characters), labels readable.
- Typing must finish BEFORE the next action starts; if a snippet is cut early, make `n` smaller or move the cue.
- If the recording is not 9:19.5, crop/scale is automatic (`force_original_aspect_ratio=increase,crop`) but check that the important part of the screen is not cut.

### 6. Deliver
Give the mp4 to the user (SendUserFile, `display: attach`, and tell the path). If the file is large (> 50 MB) re-encode with `-crf 23`. Tell him in Uzbek Cyrillic: length, which code was shown at which action, and that he can ask to change labels, speed, colors, or an Instagram 9:16 version (code under the phone).

## Style notes
- Editor colors: Tokyo-Night style; accent orange `#ffb066` (ZOG brand orange); purple + orange glow background.
- Keep code lines <= 92 chars (build.js trims). Use real code only; if a function is long, show its first 18-24 lines.
- Do not publish anything and do not push to the site repo; the video is a separate deliverable.
