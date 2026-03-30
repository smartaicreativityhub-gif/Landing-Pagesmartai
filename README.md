#<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Victoria Adano | The Branding Queen</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,500;0,700;1,400;1,700&family=Jost:wght@300;400;500;600&display=swap" rel="stylesheet">
<style>
:root{
  --ivory:#F5F5F0;--white:#FFFFFF;--deep:#0A0A0A;--terra:#B85C38;--gold:#C9A84C;
  --sage:#5C7A5F;--blush:#F0E6DC;--mid:#888;--light:#F8F8F5;--border:rgba(0,0,0,0.08);
  --ease:cubic-bezier(0.25,0.46,0.45,0.94);
}
*,*::before,*::after{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth;font-size:16px}
body{font-family:'Jost',sans-serif;background:var(--white);color:var(--deep);overflow-x:hidden}
::-webkit-scrollbar{width:3px}::-webkit-scrollbar-thumb{background:var(--terra)}

/* ── NAV ── */
nav{
  position:fixed;top:0;left:0;right:0;z-index:500;
  display:flex;align-items:center;justify-content:space-between;
  padding:0 5vw;height:64px;
  background:rgba(255,255,255,0.94);backdrop-filter:blur(24px) saturate(180%);
  border-bottom:1px solid var(--border);transition:all .4s var(--ease);
}
.lcc-logo{display:flex;align-items:center;gap:10px;text-decoration:none}
.lcc-sq{width:40px;height:40px;background:var(--deep);border-radius:4px;display:flex;align-items:center;justify-content:center;position:relative;overflow:hidden;flex-shrink:0}
.lcc-sq::after{content:'';position:absolute;bottom:0;left:0;right:0;height:3px;background:var(--terra)}
.lcc-sq span{font-family:'Playfair Display',serif;font-size:0.95rem;font-weight:700;color:#fff;letter-spacing:.06em}
.brand-names{display:flex;flex-direction:column;line-height:1.1}
.bn-large{font-family:'Playfair Display',serif;font-size:1.15rem;font-weight:700;color:var(--terra);letter-spacing:0.01em}
.bn-small{font-size:0.58rem;letter-spacing:.22em;text-transform:uppercase;color:var(--mid);font-weight:500;margin-top:1px}
.nav-links{display:flex;gap:2rem;list-style:none}
.nav-links a{font-size:.72rem;letter-spacing:.14em;text-transform:uppercase;color:var(--mid);text-decoration:none;font-weight:500;transition:color .25s}
.nav-links a:hover{color:var(--deep)}
.nav-cta{display:flex;align-items:center;gap:.5rem;background:var(--deep);color:#fff;padding:.55rem 1.4rem;border-radius:100px;font-size:.7rem;letter-spacing:.12em;text-transform:uppercase;font-weight:600;text-decoration:none;transition:all .3s var(--ease)}
.nav-cta:hover{background:var(--terra);transform:scale(1.03)}
.hamburger{display:none;flex-direction:column;gap:5px;cursor:pointer}
.hamburger span{width:22px;height:1.5px;background:var(--deep);display:block;transition:all .3s}

/* ── DRAWER ── */
.drawer{display:none;position:fixed;inset:0;z-index:900;background:#fff;flex-direction:column;align-items:center;justify-content:center;gap:1.6rem}
.drawer.open{display:flex}
.drawer a{font-family:'Playfair Display',serif;font-size:1.8rem;color:var(--deep);text-decoration:none;font-weight:400;transition:color .2s}
.drawer a:hover{color:var(--terra)}
.dclose{position:absolute;top:1.5rem;right:1.8rem;background:none;border:none;cursor:pointer;font-size:1.3rem;color:var(--mid)}

/* ── HERO ── */
#hero{
  min-height:100vh;display:grid;grid-template-columns:1fr 1fr;
  padding-top:64px;overflow:hidden;background:var(--white);
}
.hero-left{
  padding:8rem 5vw 5rem;
  display:flex;flex-direction:column;justify-content:center;
}
.hero-kicker{display:flex;align-items:center;gap:.8rem;margin-bottom:2rem}
.hk-line{width:28px;height:1px;background:var(--terra)}
.hk-text{font-size:.65rem;letter-spacing:.26em;text-transform:uppercase;color:var(--terra);font-weight:600}
.hero-name-block{margin-bottom:1.2rem}
.hn-small{font-family:'Playfair Display',serif;font-size:clamp(1.2rem,2vw,1.6rem);font-weight:400;color:var(--mid);margin-bottom:.2rem}
.hn-large{font-family:'Playfair Display',serif;font-size:clamp(3.5rem,6vw,5.5rem);line-height:1.0;font-weight:700;color:var(--deep);letter-spacing:-.02em}
.hn-large em{font-style:italic;color:var(--terra)}
.hero-stat{display:inline-flex;align-items:center;gap:.7rem;background:var(--blush);padding:.6rem 1.2rem;border-radius:100px;margin-bottom:2rem;width:fit-content}
.hs-num{font-family:'Playfair Display',serif;font-size:1.1rem;font-weight:700;color:var(--terra)}
.hs-text{font-size:.7rem;color:var(--mid);font-weight:400;letter-spacing:.04em}
.hero-desc{font-size:1rem;line-height:1.9;color:var(--mid);max-width:440px;margin-bottom:3rem;font-weight:300}
.hero-actions{display:flex;gap:1rem;flex-wrap:wrap;align-items:center}
.btn-dark{background:var(--deep);color:#fff;padding:.85rem 2.2rem;border-radius:100px;font-size:.73rem;letter-spacing:.12em;text-transform:uppercase;font-weight:600;text-decoration:none;border:none;cursor:pointer;transition:all .35s var(--ease);font-family:'Jost',sans-serif;display:inline-flex;align-items:center;gap:.5rem}
.btn-dark:hover{background:var(--terra);transform:scale(1.03)}
.btn-outline{border:1.5px solid rgba(0,0,0,0.2);color:var(--deep);padding:.85rem 2.2rem;border-radius:100px;font-size:.73rem;letter-spacing:.12em;text-transform:uppercase;font-weight:600;text-decoration:none;transition:all .35s var(--ease);display:inline-flex;align-items:center;gap:.5rem}
.btn-outline:hover{background:var(--deep);color:#fff}
.hero-right{
  position:relative;background:var(--blush);
  display:flex;align-items:flex-end;justify-content:center;overflow:hidden;
}
.hero-right::before{content:'';position:absolute;inset:0;background:radial-gradient(circle at 40% 30%,rgba(184,92,56,.12) 0%,transparent 60%)}
.hero-photo{
  width:100%;height:100%;object-fit:cover;object-position:center top;
  display:block;transition:transform .6s var(--ease);
}
.hero-right:hover .hero-photo{transform:scale(1.02)}
.hero-badge-float{
  position:absolute;bottom:2.5rem;left:-1rem;
  background:var(--deep);color:#fff;padding:1rem 1.4rem;border-radius:4px;
  box-shadow:0 12px 40px rgba(0,0,0,.22);z-index:2;
}
.hbf-n{font-family:'Playfair Display',serif;font-size:1.8rem;color:var(--gold);line-height:1;font-weight:600}
.hbf-l{font-size:.6rem;letter-spacing:.14em;text-transform:uppercase;color:rgba(255,255,255,.5);margin-top:.25rem}

/* ── TRUST STRIP ── */
#trust{background:var(--deep);padding:2rem 5vw;display:flex;align-items:center;justify-content:center;flex-wrap:wrap;gap:2rem}
.trust-stat{display:flex;align-items:center;gap:.8rem;padding:.5rem 1.5rem;border-right:1px solid rgba(255,255,255,.1)}
.trust-stat:last-child{border-right:none}
.ts-n{font-family:'Playfair Display',serif;font-size:1.5rem;color:var(--gold);font-weight:600}
.ts-l{font-size:.68rem;color:rgba(255,255,255,.5);letter-spacing:.08em;max-width:100px;line-height:1.4}

/* ── BRANDS PILLS ── */
#brands{padding:2rem 5vw;display:flex;align-items:center;justify-content:center;flex-wrap:wrap;gap:1.2rem;background:var(--light);border-bottom:1px solid var(--border)}
.r-label{font-size:.6rem;letter-spacing:.24em;text-transform:uppercase;color:var(--mid)}
.r-pill{display:flex;align-items:center;gap:.6rem;padding:.5rem 1.3rem;border:1px solid var(--border);border-radius:100px;font-size:.7rem;letter-spacing:.07em;text-transform:uppercase;color:var(--mid);font-weight:500;transition:all .3s}
.r-pill:hover{border-color:var(--terra);color:var(--terra)}
.rdot{width:6px;height:6px;border-radius:50%;flex-shrink:0}
.rt{background:var(--terra)}.rg{background:var(--gold)}.rs{background:var(--sage)}

/* ── SECTION BASE ── */
section{padding:7rem 5vw}
.eyebrow{display:flex;align-items:center;gap:.8rem;margin-bottom:1.2rem}
.eline{width:28px;height:1px;background:var(--terra)}
.etag{font-size:.64rem;letter-spacing:.24em;text-transform:uppercase;color:var(--terra);font-weight:600}
.stitle{font-family:'Playfair Display',serif;font-size:clamp(2rem,3.5vw,2.8rem);font-weight:500;line-height:1.15;margin-bottom:1.6rem}
.stitle em{font-style:italic;color:var(--terra)}
.sbody{font-size:1rem;line-height:1.95;color:var(--mid);font-weight:300}

/* ── ABOUT ── */
#about{display:grid;grid-template-columns:1fr 1fr;gap:6rem;align-items:center;background:var(--white)}
.about-photo-wrap{position:relative}
.about-photo{width:100%;border-radius:4px;display:block;object-fit:cover;aspect-ratio:4/5;box-shadow:0 24px 80px rgba(0,0,0,.1)}
.about-float{position:absolute;bottom:2rem;right:-1.5rem;background:var(--deep);padding:1.2rem 1.5rem;border-radius:4px;box-shadow:0 12px 40px rgba(0,0,0,.2)}
.af-label{font-size:.58rem;letter-spacing:.18em;text-transform:uppercase;color:var(--gold);margin-bottom:.4rem}
.af-val{font-family:'Playfair Display',serif;font-size:1.4rem;color:#fff;line-height:1}
.about-text .sbody{max-width:520px}
.a-stats{display:grid;grid-template-columns:1fr 1fr;gap:1rem;margin-top:2.5rem}
.astat{background:var(--light);padding:1.4rem;border-radius:4px;border-left:2px solid var(--terra);transition:all .35s var(--ease)}
.astat:hover{background:var(--blush);transform:translateX(4px)}
.astat-n{font-family:'Playfair Display',serif;font-size:2.2rem;color:var(--terra);line-height:1;font-weight:600}
.astat-l{font-size:.68rem;color:var(--mid);margin-top:.4rem;letter-spacing:.04em}

/* ── TIMER ── */
#timer-section{background:var(--deep);padding:5rem 5vw;text-align:center}
.timer-pre{font-size:.65rem;letter-spacing:.24em;text-transform:uppercase;color:var(--gold);margin-bottom:1.2rem}
.timer-title{font-family:'Playfair Display',serif;font-size:clamp(1.6rem,3vw,2.4rem);color:#fff;margin-bottom:.6rem;font-weight:500}
.timer-sub{font-size:.9rem;color:rgba(255,255,255,.5);margin-bottom:3rem;font-weight:300}
.countdown{display:flex;gap:1.5rem;justify-content:center;flex-wrap:wrap;margin-bottom:3rem}
.cd-block{background:rgba(255,255,255,.06);border:1px solid rgba(255,255,255,.1);padding:1.4rem 1.8rem;border-radius:4px;min-width:90px;text-align:center;transition:border-color .3s}
.cd-block:hover{border-color:rgba(201,168,76,.4)}
.cd-num{font-family:'Playfair Display',serif;font-size:2.5rem;color:var(--gold);line-height:1;font-weight:600}
.cd-label{font-size:.6rem;letter-spacing:.18em;text-transform:uppercase;color:rgba(255,255,255,.4);margin-top:.4rem}

/* ── SLIDER ── */
#slides{padding:0;overflow:hidden;background:var(--light)}
.slider-wrap{position:relative;overflow:hidden}
.slides-track{display:flex;transition:transform .6s var(--ease)}
.slide{flex:0 0 100%;min-height:500px;display:grid;grid-template-columns:1fr 1fr;align-items:center}
.slide-img-side{background:var(--blush);overflow:hidden;height:500px}
.slide-img-side img{width:100%;height:100%;object-fit:cover;object-position:top}
.slide-content{padding:5rem 5vw}
.slider-nav{position:absolute;bottom:2rem;left:50%;transform:translateX(-50%);display:flex;gap:.6rem;z-index:10}
.snav-dot{width:8px;height:8px;border-radius:50%;background:rgba(0,0,0,.2);cursor:pointer;transition:all .3s;border:none;padding:0}
.snav-dot.active{background:var(--terra);width:24px;border-radius:4px}
.slider-btn{position:absolute;top:50%;transform:translateY(-50%);background:var(--white);border:1px solid var(--border);width:44px;height:44px;border-radius:50%;display:flex;align-items:center;justify-content:center;cursor:pointer;z-index:10;transition:all .3s;box-shadow:0 4px 20px rgba(0,0,0,.08)}
.slider-btn:hover{background:var(--deep);color:#fff;border-color:var(--deep)}
.slider-btn.prev{left:2rem}.slider-btn.next{right:2rem}

/* ── VISION ── */
#vision{background:var(--deep);color:#fff}
#vision .stitle{color:#fff}.#vision .stitle em{color:var(--gold)}
#vision .etag{color:var(--gold)}.#vision .eline{background:var(--gold)}
.vmg{display:grid;grid-template-columns:repeat(3,1fr);gap:1.5rem;margin-top:3.5rem}
.vc{border:1px solid rgba(255,255,255,.08);padding:2.2rem;border-radius:4px;transition:all .4s var(--ease);position:relative;overflow:hidden}
.vc::before{content:'';position:absolute;top:0;left:0;right:0;height:2px}
.vc.v::before{background:var(--terra)}.vc.m::before{background:var(--gold)}.vc.g::before{background:var(--sage)}
.vc:hover{border-color:rgba(255,255,255,.18);transform:translateY(-5px)}
.vc-icon{margin-bottom:1.5rem}.vc-tag{font-size:.6rem;letter-spacing:.22em;text-transform:uppercase;color:var(--gold);margin-bottom:.6rem}
.vc-title{font-family:'Playfair Display',serif;font-size:1.3rem;color:#fff;margin-bottom:.9rem;font-weight:400}
.vc-text{font-size:.84rem;line-height:1.85;color:rgba(255,255,255,.5);font-weight:300}

/* ── BRAND SECTIONS ── */
.brand-section{border-top:1px solid var(--border)}
.brand-section:nth-child(even){background:var(--light)}
.brand-hdr{display:flex;align-items:flex-end;justify-content:space-between;margin-bottom:3.5rem;flex-wrap:wrap;gap:2rem}
.bbadge{display:inline-flex;align-items:center;gap:.5rem;padding:.28rem .8rem;border-radius:100px;font-size:.58rem;letter-spacing:.18em;text-transform:uppercase;font-weight:600;margin-bottom:1rem}
.bt-pill{background:rgba(184,92,56,.1);color:var(--terra)}
.bg-pill{background:rgba(201,168,76,.1);color:#8B6D14}
.bs-pill{background:rgba(92,122,95,.12);color:#3A6040}
.brand-title{font-family:'Playfair Display',serif;font-size:clamp(1.7rem,3vw,2.3rem);font-weight:500}
.brand-title em{font-style:italic;color:var(--terra)}
.brand-desc{font-size:.9rem;line-height:1.9;color:var(--mid);max-width:300px;font-weight:300}
.what-strip{background:var(--deep);padding:2rem 3rem;display:flex;align-items:flex-start;gap:2.5rem;flex-wrap:wrap;margin-top:2.5rem;border-radius:4px}
.ws-item{display:flex;align-items:flex-start;gap:.9rem;flex:1;min-width:180px}
.ws-icon{flex-shrink:0;margin-top:2px}
.ws-title{font-size:.72rem;letter-spacing:.1em;text-transform:uppercase;color:#fff;margin-bottom:.35rem;font-weight:500}
.ws-text{font-size:.76rem;line-height:1.65;color:rgba(255,255,255,.45);font-weight:300}
.courses-label{font-family:'Playfair Display',serif;font-size:1.2rem;font-weight:400;margin:3.5rem 0 1.8rem;color:var(--deep)}
.hscroll{overflow-x:auto;padding-bottom:1.5rem;scrollbar-width:thin;scrollbar-color:var(--terra) #eee}
.hscroll::-webkit-scrollbar{height:2px}.hscroll::-webkit-scrollbar-thumb{background:var(--terra)}
.hcards{display:flex;gap:1.2rem;min-width:max-content}
.hcard{width:265px;flex-shrink:0;background:#fff;border:1px solid var(--border);padding:1.8rem;border-radius:4px;transition:all .4s var(--ease);position:relative;overflow:hidden}
.hcard::after{content:'';position:absolute;bottom:0;left:0;width:0;height:2px;background:var(--terra);transition:width .4s ease}
.hcard:hover{transform:translateY(-5px);box-shadow:0 16px 50px rgba(0,0,0,.07)}.hcard:hover::after{width:100%}
.hc-icon{margin-bottom:1.2rem}
.hc-type{font-size:.56rem;letter-spacing:.18em;text-transform:uppercase;color:var(--mid);margin-bottom:.5rem;font-weight:500}
.hc-title{font-family:'Playfair Display',serif;font-size:1.05rem;margin-bottom:.7rem;font-weight:500;line-height:1.3}
.hc-desc{font-size:.79rem;line-height:1.75;color:var(--mid);margin-bottom:1.2rem;font-weight:300}
.hc-price{font-family:'Playfair Display',serif;font-size:1.05rem;color:var(--terra);font-weight:600}
.hc-cta{display:inline-flex;align-items:center;gap:.4rem;margin-top:1rem;font-size:.68rem;letter-spacing:.12em;text-transform:uppercase;color:var(--deep);font-weight:600;text-decoration:none;transition:all .2s}
.hc-cta:hover{color:var(--terra);gap:.7rem}

/* ── PREMIUM SERVICES ── */
#premium{background:var(--deep);color:#fff}
.prem-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:1.5rem;margin-top:3rem}
.prem-card{background:rgba(255,255,255,.04);border:1px solid rgba(255,255,255,.1);padding:2.4rem;border-radius:4px;transition:all .4s var(--ease);position:relative;overflow:hidden}
.prem-card::before{content:'';position:absolute;top:0;left:0;right:0;height:2px;background:var(--gold)}
.prem-card:hover{background:rgba(255,255,255,.07);transform:translateY(-4px)}
.pc-icon{margin-bottom:1.5rem}
.pc-type{font-size:.58rem;letter-spacing:.2em;text-transform:uppercase;color:var(--gold);margin-bottom:.6rem}
.pc-title{font-family:'Playfair Display',serif;font-size:1.3rem;color:#fff;margin-bottom:.8rem;font-weight:400}
.pc-desc{font-size:.82rem;line-height:1.8;color:rgba(255,255,255,.5);margin-bottom:1.5rem;font-weight:300}
.pc-price{font-family:'Playfair Display',serif;font-size:1.5rem;color:var(--gold);font-weight:600}
.pc-per{font-size:.65rem;color:rgba(255,255,255,.3);font-weight:300;margin-left:.3rem}
.pc-cta{display:inline-flex;align-items:center;gap:.4rem;margin-top:1.2rem;font-size:.68rem;letter-spacing:.12em;text-transform:uppercase;color:rgba(255,255,255,.7);font-weight:600;text-decoration:none;transition:color .2s;cursor:pointer;background:none;border:none;font-family:'Jost',sans-serif}
.pc-cta:hover{color:var(--gold)}

/* ── BOOKING ── */
#booking{background:var(--light)}
.booking-grid{display:grid;grid-template-columns:1fr 1fr;gap:4rem;align-items:start;margin-top:3rem}
.booking-options{display:flex;flex-direction:column;gap:1.2rem}
.b-option{background:#fff;border:1px solid var(--border);padding:1.8rem;border-radius:4px;cursor:pointer;transition:all .35s var(--ease);display:flex;justify-content:space-between;align-items:center}
.b-option:hover,.b-option.active{border-color:var(--terra);box-shadow:0 8px 30px rgba(184,92,56,.1)}
.b-option.active{background:rgba(184,92,56,.03)}
.bo-title{font-family:'Playfair Display',serif;font-size:1.1rem;font-weight:400;margin-bottom:.3rem}
.bo-desc{font-size:.78rem;color:var(--mid);font-weight:300}
.bo-price{font-family:'Playfair Display',serif;font-size:1.4rem;color:var(--terra);font-weight:600;text-align:right;white-space:nowrap}
.bo-per{font-size:.6rem;color:var(--mid);display:block;text-align:right}
.booking-form{background:#fff;border:1px solid var(--border);padding:2.5rem;border-radius:4px}
.bf-title{font-family:'Playfair Display',serif;font-size:1.5rem;margin-bottom:.4rem;font-weight:400}
.bf-sub{font-size:.82rem;color:var(--mid);margin-bottom:2rem;font-weight:300}
.fg{margin-bottom:1.2rem}
.fg label{display:block;font-size:.6rem;letter-spacing:.16em;text-transform:uppercase;color:var(--mid);margin-bottom:.45rem;font-weight:500}
.fg input,.fg select,.fg textarea{width:100%;padding:.8rem .95rem;border:1px solid var(--border);border-radius:4px;font-family:'Jost',sans-serif;font-size:.88rem;background:var(--light);color:var(--deep);outline:none;transition:border-color .25s;font-weight:300}
.fg input:focus,.fg select:focus,.fg textarea:focus{border-color:var(--terra);background:#fff}
.fg textarea{min-height:90px;resize:vertical}
.f2{display:grid;grid-template-columns:1fr 1fr;gap:1rem}
.fsub{width:100%;padding:.9rem;background:var(--deep);color:#fff;border:none;border-radius:4px;cursor:pointer;font-family:'Jost',sans-serif;font-size:.72rem;letter-spacing:.16em;text-transform:uppercase;font-weight:600;transition:all .35s var(--ease);margin-top:.5rem}
.fsub:hover{background:var(--terra)}

/* ── PAYMENT SECTION ── */
#payment-info{background:var(--white);padding:4rem 5vw;border-top:1px solid var(--border)}
.pay-title{font-family:'Playfair Display',serif;font-size:1.4rem;text-align:center;margin-bottom:.5rem;font-weight:400}
.pay-sub{font-size:.82rem;color:var(--mid);text-align:center;margin-bottom:2.5rem;font-weight:300}
.pay-grid{display:flex;gap:1rem;flex-wrap:wrap;justify-content:center}
.pay-card{background:var(--light);border:1px solid var(--border);padding:1.2rem 2rem;border-radius:4px;text-align:center;transition:all .3s var(--ease);min-width:140px}
.pay-card:hover{border-color:var(--terra);transform:translateY(-2px)}
.pay-icon{font-size:1.5rem;margin-bottom:.5rem;display:block}
.pay-name{font-size:.72rem;letter-spacing:.1em;text-transform:uppercase;color:var(--mid);font-weight:500}
.pay-detail{font-size:.68rem;color:var(--terra);margin-top:.2rem}

/* ── LANDING PAGE CTA ── */
#lp-cta{
  background:linear-gradient(135deg,var(--terra) 0%,#8B3E25 100%);
  color:#fff;padding:5rem 5vw;text-align:center;position:relative;overflow:hidden
}
#lp-cta::before{content:'';position:absolute;top:-50px;right:-50px;width:300px;height:300px;border-radius:50%;background:rgba(255,255,255,.05)}
.lp-title{font-family:'Playfair Display',serif;font-size:clamp(1.8rem,3vw,2.6rem);font-weight:500;margin-bottom:1rem;position:relative}
.lp-sub{font-size:1rem;color:rgba(255,255,255,.75);max-width:500px;margin:0 auto 2.5rem;font-weight:300;line-height:1.8;position:relative}
.lp-btn{display:inline-flex;align-items:center;gap:.6rem;background:#fff;color:var(--terra);padding:1rem 2.5rem;border-radius:100px;font-size:.75rem;letter-spacing:.14em;text-transform:uppercase;font-weight:700;text-decoration:none;transition:all .35s var(--ease);position:relative}
.lp-btn:hover{background:var(--deep);color:#fff;transform:scale(1.03)}

/* ── EBOOKS ── */
#ebooks{background:var(--light)}
.ebooks-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:1.5rem;margin-top:3rem}
.ebook-card{background:#fff;border:1px solid var(--border);border-radius:4px;overflow:hidden;transition:all .4s var(--ease)}
.ebook-card:hover{transform:translateY(-5px);box-shadow:0 16px 50px rgba(0,0,0,.08)}
.ebook-cover{height:200px;display:flex;align-items:center;justify-content:center;position:relative}
.ec-1{background:linear-gradient(135deg,#2D4A32,#5C7A5F)}
.ec-2{background:linear-gradient(135deg,#8B3E25,var(--terra))}
.ec-3{background:linear-gradient(135deg,#4A3520,#8B6D14)}
.ebook-body{padding:1.6rem}
.eb-title{font-family:'Playfair Display',serif;font-size:1.05rem;margin-bottom:.5rem;font-weight:400}
.eb-desc{font-size:.78rem;color:var(--mid);line-height:1.7;margin-bottom:1.2rem;font-weight:300}
.eb-price{font-family:'Playfair Display',serif;font-size:1.1rem;color:var(--terra);font-weight:600}
.eb-btn{display:block;margin-top:1rem;text-align:center;padding:.7rem;background:var(--deep);color:#fff;border-radius:4px;font-size:.68rem;letter-spacing:.12em;text-transform:uppercase;font-weight:600;text-decoration:none;transition:background .3s}
.eb-btn:hover{background:var(--terra)}

/* ── TESTIMONIALS ── */
#testimonials{background:var(--blush)}
.tgrid{display:grid;grid-template-columns:repeat(3,1fr);gap:1.8rem;margin-top:3.5rem}
.tcard{background:#fff;padding:2.2rem;border-radius:4px;box-shadow:0 2px 20px rgba(0,0,0,.05);transition:all .4s var(--ease);position:relative}
.tcard:hover{transform:translateY(-4px);box-shadow:0 12px 40px rgba(0,0,0,.09)}
.tq{font-family:'Playfair Display',serif;font-size:3rem;color:var(--terra);line-height:.8;opacity:.15;position:absolute;top:1.2rem;right:1.4rem}
.tstar{color:var(--gold);font-size:.68rem;letter-spacing:.15em;margin-bottom:1rem}
.ttext{font-family:'Playfair Display',serif;font-size:.93rem;line-height:1.85;color:var(--deep);font-style:italic;margin-bottom:1.6rem}
.tauthor{display:flex;align-items:center;gap:.8rem}
.tav{width:38px;height:38px;border-radius:50%;background:linear-gradient(135deg,var(--terra),var(--gold));display:flex;align-items:center;justify-content:center;color:#fff;font-weight:700;font-size:.72rem;flex-shrink:0}
.tname{font-size:.82rem;font-weight:500}.trole{font-size:.68rem;color:var(--mid);font-weight:300}

/* ── SIGNUP ── */
#signup{background:var(--terra);color:#fff;text-align:center}
#signup .stitle{color:#fff}.#signup .stitle em{color:rgba(255,255,255,.7)}
#signup .eyebrow{justify-content:center}
.sform{display:flex;gap:.8rem;max-width:480px;margin:2.5rem auto 0;flex-wrap:wrap;justify-content:center}
.sinput{flex:1;min-width:185px;padding:.85rem 1.1rem;border:none;border-radius:4px;font-family:'Jost',sans-serif;font-size:.86rem;background:rgba(255,255,255,.96);color:var(--deep);outline:none}
.sinput::placeholder{color:#999}
.sbtn{padding:.85rem 1.6rem;background:var(--deep);color:#fff;border:none;border-radius:4px;cursor:pointer;font-family:'Jost',sans-serif;font-size:.68rem;letter-spacing:.14em;text-transform:uppercase;font-weight:600;transition:all .3s}
.sbtn:hover{background:#000}
.snote{font-size:.68rem;color:rgba(255,255,255,.45);margin-top:1rem}

/* ── CONTACT ── */
#contact{display:grid;grid-template-columns:1fr 1fr;gap:5rem;align-items:start;background:var(--white)}
.ci{display:flex;gap:1.1rem;align-items:flex-start;margin-bottom:2rem}
.ci-icon{width:40px;height:40px;background:var(--light);border-radius:4px;display:flex;align-items:center;justify-content:center;flex-shrink:0}
.ci-label{font-size:.6rem;letter-spacing:.16em;text-transform:uppercase;color:var(--mid);margin-bottom:.25rem;font-weight:500}
.ci-val{font-size:.88rem;color:var(--deep);font-weight:400}
.ci-val a{color:var(--terra);text-decoration:none}
.csoc{display:flex;gap:.7rem;flex-wrap:wrap;margin-top:2.2rem}
.csl{display:flex;align-items:center;gap:.4rem;padding:.48rem .9rem;border:1px solid var(--border);border-radius:100px;font-size:.65rem;letter-spacing:.1em;text-transform:uppercase;color:var(--deep);text-decoration:none;font-weight:500;transition:all .3s}
.csl:hover{background:var(--deep);color:#fff;border-color:var(--deep)}
.cform{background:var(--light);padding:2.5rem;border-radius:4px}

/* ── FOOTER ── */
footer{background:var(--deep);color:rgba(255,255,255,.5);padding:5rem 5vw 2.5rem}
.f-grid{display:grid;grid-template-columns:2fr 1fr 1fr 1fr;gap:4rem;margin-bottom:4rem}
.f-brand h3{font-family:'Playfair Display',serif;font-size:1.3rem;color:#fff;margin-bottom:1rem;font-weight:400}
.f-brand p{font-size:.79rem;line-height:1.85;max-width:250px;font-weight:300}
.fi-row{display:flex;gap:.6rem;margin-top:1.3rem}
.fi{color:rgba(255,255,255,.35);transition:color .25s}.fi:hover{color:#fff}
.fcol h4{font-size:.6rem;letter-spacing:.22em;text-transform:uppercase;color:var(--gold);margin-bottom:1.3rem;font-weight:600}
.fcol ul{list-style:none}.fcol ul li{margin-bottom:.65rem}
.fcol ul li a{font-size:.79rem;color:rgba(255,255,255,.4);text-decoration:none;transition:color .25s;font-weight:300}
.fcol ul li a:hover{color:rgba(255,255,255,.88)}
.f-bottom{border-top:1px solid rgba(255,255,255,.07);padding-top:2rem;display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:1rem}
.f-bottom p{font-size:.71rem;font-weight:300}
.f-bottom span{color:var(--terra)}

/* ── ANIMATIONS ── */
@keyframes fadeUp{from{opacity:0;transform:translateY(26px)}to{opacity:1;transform:translateY(0)}}
.fu{opacity:0;animation:fadeUp .85s var(--ease) forwards}
.d1{animation-delay:.1s}.d2{animation-delay:.22s}.d3{animation-delay:.36s}.d4{animation-delay:.5s}.d5{animation-delay:.65s}
.reveal{opacity:0;transform:translateY(20px);transition:opacity .7s ease,transform .7s ease}
.reveal.visible{opacity:1;transform:translateY(0)}
[id]{scroll-margin-top:64px}

/* ── MODAL ── */
.modal-bg{display:none;position:fixed;inset:0;background:rgba(0,0,0,.55);z-index:800;backdrop-filter:blur(4px);align-items:center;justify-content:center}
.modal-bg.open{display:flex}
.modal{background:#fff;padding:2.5rem;border-radius:4px;max-width:480px;width:90%;max-height:90vh;overflow-y:auto;position:relative}
.modal-close{position:absolute;top:1rem;right:1rem;background:none;border:none;cursor:pointer;font-size:1.1rem;color:var(--mid)}
.modal h3{font-family:'Playfair Display',serif;font-size:1.5rem;margin-bottom:.4rem;font-weight:400}
.modal p{font-size:.82rem;color:var(--mid);margin-bottom:1.8rem;font-weight:300}
.modal .fg{margin-bottom:1rem}

/* ── RESPONSIVE ── */
@media(max-width:960px){
  nav{padding:0 1.5rem}.nav-links,.nav-cta{display:none}.hamburger{display:flex}
  section{padding:5rem 1.5rem}
  #hero{grid-template-columns:1fr}.hero-left{padding:5rem 1.5rem 3rem}.hero-right{height:60vw}
  #about,#contact,#booking .booking-grid{grid-template-columns:1fr;gap:3rem}
  .vmg,.prem-grid,.tgrid,.ebooks-grid{grid-template-columns:1fr}
  .f-grid{grid-template-columns:1fr 1fr;gap:2.5rem}
  #trust{padding:2rem 1.5rem}.what-strip{padding:1.5rem}
  .slide{grid-template-columns:1fr}.slide-img-side{height:240px}
}
@media(max-width:600px){.f-grid{grid-template-columns:1fr}.f2{grid-template-columns:1fr}.lcc-wordmark{display:none}}
</style>
</head>
<body>

<!-- DRAWER -->
<div class="drawer" id="drawer">
  <button class="dclose" onclick="closeDrawer()">&#10005;</button>
  <a href="#about" onclick="closeDrawer()">About</a>
  <a href="#vision" onclick="closeDrawer()">Vision</a>
  <a href="#leadway-branding" onclick="closeDrawer()">Leadway Branding</a>
  <a href="#leadway-coaching" onclick="closeDrawer()">Leadway Coaching</a>
  <a href="#smartai" onclick="closeDrawer()">SmartAI Academy</a>
  <a href="#premium" onclick="closeDrawer()">Premium Services</a>
  <a href="#booking" onclick="closeDrawer()">Book a Session</a>
  <a href="#contact" onclick="closeDrawer()">Contact</a>
</div>

<!-- BOOKING MODAL -->
<div class="modal-bg" id="bookModal">
  <div class="modal">
    <button class="modal-close" onclick="closeModal('bookModal')">&#10005;</button>
    <h3>Book a Session</h3>
    <p>Fill your details and Victoria will confirm your booking within 24 hours.</p>
    <div class="fg"><label>Full Name</label><input type="text" placeholder="Your full name"></div>
    <div class="fg"><label>Email</label><input type="email" placeholder="youremail@example.com"></div>
    <div class="fg"><label>WhatsApp Number</label><input type="tel" placeholder="+234..."></div>
    <div class="fg">
      <label>Session Type</label>
      <select>
        <option>Clarity Coaching Session (1hr) - &#8358;20,000</option>
        <option>1-on-1 Personal Branding Mentorship</option>
        <option>Life Coaching Session</option>
        <option>Brand Clarity Bootcamp</option>
      </select>
    </div>
    <div class="fg"><label>Preferred Date</label><input type="date"></div>
    <div class="fg"><label>Message (Optional)</label><textarea placeholder="Tell me what you need help with..."></textarea></div>
    <button class="fsub" onclick="handleBooking()">Confirm Booking</button>
  </div>
</div>

<!-- LP COURSE MODAL -->
<div class="modal-bg" id="lpModal">
  <div class="modal">
    <button class="modal-close" onclick="closeModal('lpModal')">&#10005;</button>
    <h3>Landing Page Training</h3>
    <p>Get instant access to the course on how to create a landing page that converts. Fill your details below.</p>
    <div class="fg"><label>Full Name</label><input type="text" placeholder="Your full name"></div>
    <div class="fg"><label>Email</label><input type="email" placeholder="youremail@example.com"></div>
    <div class="fg"><label>WhatsApp</label><input type="tel" placeholder="+234..."></div>
    <button class="fsub" onclick="handleLP()">Get Access Now</button>
    <p style="font-size:.7rem;color:var(--mid);text-align:center;margin-top:.8rem">Payment link will be sent to your WhatsApp</p>
  </div>
</div>

<!-- NAV -->
<nav>
  <a href="#hero" class="lcc-logo">
    <div class="lcc-sq"><span>LCC</span></div>
    <div class="brand-names">
      <span class="bn-large">Victoria Adano</span>
      <span class="bn-small">The Branding Queen</span>
    </div>
  </a>
  <ul class="nav-links">
    <li><a href="#about">About</a></li>
    <li><a href="#vision">Vision</a></li>
    <li><a href="#leadway-branding">LBA</a></li>
    <li><a href="#leadway-coaching">LCC</a></li>
    <li><a href="#smartai">SmartAI</a></li>
    <li><a href="#premium">Premium</a></li>
    <li><a href="#contact">Contact</a></li>
  </ul>
  <a href="https://wa.me/message/GLOOWVVOJ66PF1" target="_blank" class="nav-cta">
    <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"/></svg>
    Chat on WhatsApp
  </a>
  <div class="hamburger" onclick="openDrawer()"><span></span><span></span><span></span></div>
</nav>

<!-- HERO -->
<section id="hero">
  <div class="hero-left">
    <div class="hero-kicker fu"><div class="hk-line"></div><span class="hk-text">TEDx Speaker &nbsp;&middot;&nbsp; Brand Expert &nbsp;&middot;&nbsp; AI Educator</span></div>
    <div class="hero-name-block fu d1">
      <p class="hn-small">Meet Coach</p>
      <h1 class="hn-large">Victoria<br><em>Adano</em></h1>
    </div>
    <div class="hero-stat fu d2">
      <span class="hs-num">2,500+</span>
      <span class="hs-text">Individuals Trained &amp; Transformed</span>
    </div>
    <p class="hero-desc fu d3">I help entrepreneurs, professionals, and everyday people build powerful personal brands, master AI tools, and create lives they are proud to show up for. Based in Nigeria. Building for Africa and beyond.</p>
    <div class="hero-actions fu d4">
      <button class="btn-dark" onclick="openModal('bookModal')">
        <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="4" width="18" height="18" rx="2" ry="2"/><line x1="16" y1="2" x2="16" y2="6"/><line x1="8" y1="2" x2="8" y2="6"/><line x1="3" y1="10" x2="21" y2="10"/></svg>
        Book a Session
      </button>
      <a href="#leadway-branding" class="btn-outline">Explore Services</a>
    </div>
  </div>
  <div class="hero-right">
    <img src="data:image/jpeg;base64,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" alt="Coach Victoria Adano" class="hero-photo">
    <div class="hero-badge-float">
      <div class="hbf-n">2,500+</div>
      <div class="hbf-l">Lives Transformed</div>
    </div>
  </div>
</section>

<!-- TRUST STRIP -->
<div id="trust">
  <div class="trust-stat"><div><div class="ts-n">2,500+</div><div class="ts-l">Individuals Trained</div></div></div>
  <div class="trust-stat"><div><div class="ts-n">5+</div><div class="ts-l">Years Experience</div></div></div>
  <div class="trust-stat"><div><div class="ts-n">3</div><div class="ts-l">Thriving Brands</div></div></div>
  <div class="trust-stat"><div><div class="ts-n">TEDx</div><div class="ts-l">Verified Speaker</div></div></div>
</div>

<!-- BRANDS -->
<div id="brands">
  <span class="r-label">My Brands</span>
  <div class="r-pill"><span class="rdot rt"></span>Victoria Adano &mdash; The Branding Queen</div>
  <div class="r-pill"><span class="rdot rg"></span>SmartAI Digital Skills Academy</div>
  <div class="r-pill"><span class="rdot rs"></span>Leadway Coaching Consults Ltd</div>
</div>

<!-- ABOUT -->
<section id="about">
  <div class="about-photo-wrap reveal">
    <img src="data:image/jpeg;base64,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" alt="Victoria Adano" class="about-photo">
    <div class="about-float">
      <div class="af-label">Coach Victoria Has Trained</div>
      <div class="af-val">2,500+</div>
    </div>
  </div>
  <div class="about-text">
    <div class="eyebrow reveal"><div class="eline"></div><span class="etag">About Victoria</span></div>
    <h2 class="stitle reveal">Building Brands.<br><em>Transforming Lives.</em></h2>
    <p class="sbody reveal">I am Victoria Adano &mdash; Personal Branding Expert, AI Trainer, TEDx Speaker, Life Coach, and classroom teacher. <strong>Coach Victoria has trained over 2,500 individuals</strong> across Nigeria and beyond.</p>
    <p class="sbody reveal" style="margin-top:1.2rem">I run two purpose-driven brands: SmartAI Digital Skills Academy, where I train beginners to earn with AI tools, and Leadway Coaching Consults Ltd, where I guide individuals to clarity, confidence, and meaningful impact.</p>
    <div class="a-stats">
      <div class="astat reveal"><div class="astat-n">2,500+</div><div class="astat-l">Individuals Trained</div></div>
      <div class="astat reveal"><div class="astat-n">5+</div><div class="astat-l">Years of brand building</div></div>
      <div class="astat reveal"><div class="astat-n">3</div><div class="astat-l">Thriving brands</div></div>
      <div class="astat reveal"><div class="astat-n">TEDx</div><div class="astat-l">Speaker &amp; thought leader</div></div>
    </div>
  </div>
</section>

<!-- COUNTDOWN TIMER -->
<section id="timer-section">
  <div class="timer-pre reveal">Next Training</div>
  <h2 class="stitle reveal" style="color:#fff">Landing Page <em style="color:var(--gold)">Training Programme</em></h2>
  <p class="timer-sub reveal">Learn how to build high-converting landing pages that turn visitors into paying clients. Seats are limited.</p>
  <div class="countdown reveal" id="countdown">
    <div class="cd-block"><div class="cd-num" id="cd-days">00</div><div class="cd-label">Days</div></div>
    <div class="cd-block"><div class="cd-num" id="cd-hours">00</div><div class="cd-label">Hours</div></div>
    <div class="cd-block"><div class="cd-num" id="cd-mins">00</div><div class="cd-label">Minutes</div></div>
    <div class="cd-block"><div class="cd-num" id="cd-secs">00</div><div class="cd-label">Seconds</div></div>
  </div>
  <button class="btn-dark" onclick="openModal('bookModal')" style="margin:0 auto;background:var(--gold);color:var(--deep)">
    <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M22 11.08V12a10 10 0 1 1-5.93-9.14"/><polyline points="22 4 12 14.01 9 11.01"/></svg>
    Reserve Your Spot
  </button>
</section>

<!-- SLIDES / HIGHLIGHTS -->
<section id="slides" style="padding:0">
  <div class="slider-wrap">
    <div class="slides-track" id="slidesTrack">
      <div class="slide">
        <div class="slide-content" style="background:var(--light)">
          <div class="eyebrow"><div class="eline"></div><span class="etag">Personal Branding</span></div>
          <h3 class="stitle">Your Brand Is Your<br><em>Most Powerful Asset</em></h3>
          <p class="sbody" style="max-width:420px;margin-bottom:2rem">Coach Victoria has helped over 2,500 Nigerians discover their brand identity, own their story, and attract the right opportunities.</p>
          <button class="btn-dark" onclick="openModal('bookModal')">Book a Clarity Session</button>
        </div>
        <div class="slide-img-side">
          <img src="data:image/jpeg;base64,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" alt="Victoria Adano Personal Branding">
        </div>
      </div>
      <div class="slide">
        <div class="slide-content" style="background:var(--deep)">
          <div class="eyebrow"><div class="eline" style="background:var(--gold)"></div><span class="etag" style="color:var(--gold)">SmartAI Academy</span></div>
          <h3 class="stitle" style="color:#fff">Learn AI.<br><em style="color:var(--gold)">Earn With AI.</em></h3>
          <p class="sbody" style="max-width:420px;margin-bottom:2rem;color:rgba(255,255,255,.6)">No tech background needed. Victoria's AI training programmes teach you exactly how to use AI tools to create income in Nigeria today.</p>
          <a href="#smartai" class="btn-dark" style="background:var(--gold);color:var(--deep)">View AI Courses</a>
        </div>
        <div class="slide-img-side" style="background:#111">
          <img src="data:image/jpeg;base64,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" alt="SmartAI Training" style="opacity:.7">
        </div>
      </div>
      <div class="slide">
        <div class="slide-content" style="background:var(--blush)">
          <div class="eyebrow"><div class="eline" style="background:var(--sage)"></div><span class="etag" style="color:var(--sage)">Life Coaching</span></div>
          <h3 class="stitle">Clarity. Purpose.<br><em>Direction.</em></h3>
          <p class="sbody" style="max-width:420px;margin-bottom:2rem">One-on-one and group coaching programmes designed to help you find your purpose, build confidence, and live a life that is truly yours.</p>
          <a href="#leadway-coaching" class="btn-dark" style="background:var(--sage)">Explore Coaching</a>
        </div>
        <div class="slide-img-side" style="background:var(--sage)">
          <img src="data:image/jpeg;base64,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" alt="Life Coaching" style="mix-blend-mode:luminosity;opacity:.8">
        </div>
      </div>
    </div>
    <button class="slider-btn prev" onclick="moveSlide(-1)"><svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="15 18 9 12 15 6"/></svg></button>
    <button class="slider-btn next" onclick="moveSlide(1)"><svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="9 18 15 12 9 6"/></svg></button>
    <div class="slider-nav" id="sliderNav">
      <button class="snav-dot active" onclick="goSlide(0)"></button>
      <button class="snav-dot" onclick="goSlide(1)"></button>
      <button class="snav-dot" onclick="goSlide(2)"></button>
    </div>
  </div>
</section>

<!-- VISION -->
<section id="vision">
  <div class="eyebrow reveal"><div class="eline" style="background:var(--gold)"></div><span class="etag" style="color:var(--gold)">Leadway Coaching Consults Ltd</span></div>
  <h2 class="stitle reveal" style="color:#fff">Our Vision, <em style="color:var(--gold)">Mission &amp; Goal</em></h2>
  <p class="sbody reveal" style="color:rgba(255,255,255,.5);max-width:100%">At Leadway, every person carries untapped potential. We exist to draw it out.</p>
  <div class="vmg">
    <div class="vc v reveal">
      <div class="vc-icon"><svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="var(--terra)" stroke-width="1.4" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="10"/><line x1="12" y1="8" x2="12" y2="12"/><line x1="12" y1="16" x2="12.01" y2="16"/></svg></div>
      <div class="vc-tag">Vision</div><div class="vc-title">See the Possible</div>
      <p class="vc-text">To be Africa&rsquo;s most trusted coaching and personal development platform &mdash; raising a generation of confident, purpose-driven leaders.</p>
    </div>
    <div class="vc m reveal">
      <div class="vc-icon"><svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="var(--gold)" stroke-width="1.4" stroke-linecap="round" stroke-linejoin="round"><polyline points="22 12 18 12 15 21 9 3 6 12 2 12"/></svg></div>
      <div class="vc-tag">Mission</div><div class="vc-title">Walk You Forward</div>
      <p class="vc-text">To equip individuals with the clarity, tools, and coaching support they need to build strong brands, discover purpose, and create sustainable income.</p>
    </div>
    <div class="vc g reveal">
      <div class="vc-icon"><svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="var(--sage)" stroke-width="1.4" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="10"/><polyline points="12 6 12 12 16 14"/></svg></div>
      <div class="vc-tag">Goal</div><div class="vc-title">Lasting Transformation</div>
      <p class="vc-text">To train and mentor over 10,000 Nigerians in personal branding, life coaching, and digital skills by 2027 &mdash; turning potential into profit.</p>
    </div>
  </div>
</section>

<!-- LEADWAY BRANDING ACADEMY -->
<section id="leadway-branding" class="brand-section">
  <div class="brand-hdr">
    <div>
      <div class="bbadge bt-pill reveal"><span class="rdot rt"></span>Leadway Branding Academy</div>
      <h2 class="brand-title reveal">What We Do &amp; <em>What We Offer</em></h2>
    </div>
    <p class="brand-desc reveal">We help individuals and businesses define their brand identity, tell their story with clarity, and show up powerfully in every space.</p>
  </div>
  <div class="what-strip reveal">
    <div class="ws-item"><div class="ws-icon"><svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="var(--terra)" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M23 21v-2a4 4 0 0 0-3-3.87"/><path d="M16 3.13a4 4 0 0 1 0 7.75"/></svg></div><div><div class="ws-title">Who We Serve</div><p class="ws-text">Coaches, consultants, entrepreneurs, and organisations ready to own their brand story.</p></div></div>
    <div class="ws-item"><div class="ws-icon"><svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="var(--gold)" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><polygon points="12 2 15.09 8.26 22 9.27 17 14.14 18.18 21.02 12 17.77 5.82 21.02 7 14.14 2 9.27 8.91 8.26 12 2"/></svg></div><div><div class="ws-title">Our Approach</div><p class="ws-text">Personal, story-driven, and result-focused. Brands that attract, engage, and convert.</p></div></div>
    <div class="ws-item"><div class="ws-icon"><svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="var(--sage)" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><polyline points="22 12 18 12 15 21 9 3 6 12 2 12"/></svg></div><div><div class="ws-title">The Outcome</div><p class="ws-text">Clarity, confidence, and a brand that opens doors and commands the right fees.</p></div></div>
  </div>
  <p class="courses-label reveal">Our Courses &amp; Services</p>
  <div class="hscroll"><div class="hcards">
    <div class="hcard reveal"><div class="hc-icon"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="var(--terra)" stroke-width="1.4" stroke-linecap="round" stroke-linejoin="round"><path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"/><circle cx="12" cy="7" r="4"/></svg></div><div class="hc-type">1-on-1 Coaching</div><h4 class="hc-title">Personal Branding Intensive</h4><p class="hc-desc">A deep-dive private coaching programme to define your brand identity, clarify your message, and build your online presence.</p><div class="hc-price">From &#8358;50,000</div><button class="hc-cta" onclick="openModal('bookModal')">Book now &#8594;</button></div>
    <div class="hcard reveal"><div class="hc-icon"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="var(--terra)" stroke-width="1.4" stroke-linecap="round" stroke-linejoin="round"><path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M23 21v-2a4 4 0 0 0-3-3.87"/><path d="M16 3.13a4 4 0 0 1 0 7.75"/></svg></div><div class="hc-type">Group Training</div><h4 class="hc-title">Brand Clarity Bootcamp</h4><p class="hc-desc">Structured group training for professionals and entrepreneurs who want a standout personal brand that attracts premium clients.</p><div class="hc-price">From &#8358;25,000</div><a href="#contact" class="hc-cta">Enquire &#8594;</a></div>
    <div class="hcard reveal"><div class="hc-icon"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="var(--terra)" stroke-width="1.4" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="3" width="18" height="18" rx="2"/><line x1="3" y1="9" x2="21" y2="9"/><line x1="9" y1="21" x2="9" y2="9"/></svg></div><div class="hc-type">Done For You</div><h4 class="hc-title">Landing Page Creation</h4><p class="hc-desc">High-converting, professionally designed landing pages built for coaches and digital entrepreneurs ready to sell online.</p><div class="hc-price">From &#8358;80,000</div><a href="#contact" class="hc-cta">Get a quote &#8594;</a></div>
    <div class="hcard reveal"><div class="hc-icon"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="var(--terra)" stroke-width="1.4" stroke-linecap="round" stroke-linejoin="round"><path d="M12 20h9"/><path d="M16.5 3.5a2.121 2.121 0 0 1 3 3L7 19l-4 1 1-4L16.5 3.5z"/></svg></div><div class="hc-type">Content &amp; Copy</div><h4 class="hc-title">Brand Storytelling &amp; Copy</h4><p class="hc-desc">Craft your brand story, bio copy, and content that attracts your ideal audience and communicates your value clearly.</p><div class="hc-price">From &#8358;35,000</div><a href="#contact" class="hc-cta">Learn more &#8594;</a></div>
    <div class="hcard reveal"><div class="hc-icon"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="var(--terra)" stroke-width="1.4" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"/></svg></div><div class="hc-type">Speaking</div><h4 class="hc-title">Keynote &amp; Workshop</h4><p class="hc-desc">Invite Victoria to speak at your event on personal branding, women empowerment, and visibility in the digital age.</p><div class="hc-price">Custom pricing</div><a href="#contact" class="hc-cta">Invite me &#8594;</a></div>
  </div></div>
</section>

<!-- LEADWAY COACHING CONSULTS -->
<section id="leadway-coaching" class="brand-section">
  <div class="brand-hdr">
    <div>
      <div class="bbadge bs-pill reveal"><span class="rdot rs"></span>Leadway Coaching Consults Ltd</div>
      <h2 class="brand-title reveal">What We Do &amp; <em>What We Offer</em></h2>
    </div>
    <p class="brand-desc reveal">We coach individuals to gain clarity, overcome limiting beliefs, and build a life aligned with who they truly are.</p>
  </div>
  <div class="what-strip reveal">
    <div class="ws-item"><div class="ws-icon"><svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="var(--terra)" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><path d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78z"/></svg></div><div><div class="ws-title">Who We Coach</div><p class="ws-text">Individuals at crossroads, career changers, new leaders, and anyone who wants to show up more fully.</p></div></div>
    <div class="ws-item"><div class="ws-icon"><svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="var(--gold)" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="10"/><path d="M8 14s1.5 2 4 2 4-2 4-2"/><line x1="9" y1="9" x2="9.01" y2="9"/><line x1="15" y1="9" x2="15.01" y2="9"/></svg></div><div><div class="ws-title">How We Work</div><p class="ws-text">Deep conversations, structured frameworks, and personalised action plans that move you forward.</p></div></div>
    <div class="ws-item"><div class="ws-icon"><svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="var(--sage)" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><polyline points="22 12 18 12 15 21 9 3 6 12 2 12"/></svg></div><div><div class="ws-title">What You Gain</div><p class="ws-text">Clarity of purpose, renewed confidence, better decisions, and a life strategy built around your values.</p></div></div>
  </div>
  <p class="courses-label reveal">Our Coaching Programmes</p>
  <div class="hscroll"><div class="hcards">
    <div class="hcard reveal"><div class="hc-icon"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="var(--sage)" stroke-width="1.4" stroke-linecap="round" stroke-linejoin="round"><path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"/><circle cx="12" cy="7" r="4"/></svg></div><div class="hc-type">Clarity Session</div><h4 class="hc-title">Clarity Coaching Session</h4><p class="hc-desc">A focused 1-hour session designed to give you direction, breakthrough, and a clear next step. Perfect when you feel stuck.</p><div class="hc-price">&#8358;20,000 / 1hr</div><button class="hc-cta" onclick="openModal('bookModal')">Book now &#8594;</button></div>
    <div class="hcard reveal"><div class="hc-icon"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="var(--sage)" stroke-width="1.4" stroke-linecap="round" stroke-linejoin="round"><path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M23 21v-2a4 4 0 0 0-3-3.87"/><path d="M16 3.13a4 4 0 0 1 0 7.75"/></svg></div><div class="hc-type">Group Programme</div><h4 class="hc-title">Purpose &amp; Clarity Circle</h4><p class="hc-desc">Structured group coaching for people ready to find their purpose and walk with a community of like-minded individuals.</p><div class="hc-price">From &#8358;20,000</div><a href="#contact" class="hc-cta">Join next cohort &#8594;</a></div>
    <div class="hcard reveal"><div class="hc-icon"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="var(--sage)" stroke-width="1.4" stroke-linecap="round" stroke-linejoin="round"><rect x="2" y="7" width="20" height="14" rx="2"/><path d="M16 21V5a2 2 0 0 0-2-2h-4a2 2 0 0 0-2 2v16"/></svg></div><div class="hc-type">Corporate</div><h4 class="hc-title">Workplace Wellness &amp; Leadership</h4><p class="hc-desc">Coaching for organisations investing in their people &mdash; improving team clarity, communication, and confidence.</p><div class="hc-price">Custom pricing</div><a href="#contact" class="hc-cta">Get a proposal &#8594;</a></div>
    <div class="hcard reveal"><div class="hc-icon"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="var(--sage)" stroke-width="1.4" stroke-linecap="round" stroke-linejoin="round"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/><polyline points="14 2 14 8 20 8"/></svg></div><div class="hc-type">Self-paced</div><h4 class="hc-title">Show Up &amp; Be Seen Ebook</h4><p class="hc-desc">A practical guide for anyone who wants to stop hiding and start owning their presence &mdash; online and in real life.</p><div class="hc-price">From &#8358;5,000</div><a href="#ebooks" class="hc-cta">Get your copy &#8594;</a></div>
  </div></div>
</section>

<!-- SMARTAI -->
<section id="smartai" class="brand-section">
  <div class="brand-hdr">
    <div>
      <div class="bbadge bg-pill reveal"><span class="rdot rg"></span>SmartAI Digital Skills Academy</div>
      <h2 class="brand-title reveal">What We Do &amp; <em>What We Offer</em></h2>
    </div>
    <p class="brand-desc reveal">We train Nigerian beginners and professionals to understand, use, and earn from AI tools &mdash; without needing a tech background.</p>
  </div>
  <div class="what-strip reveal">
    <div class="ws-item"><div class="ws-icon"><svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="var(--terra)" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><rect x="2" y="3" width="20" height="14" rx="2"/><line x1="8" y1="21" x2="16" y2="21"/><line x1="12" y1="17" x2="12" y2="21"/></svg></div><div><div class="ws-title">Who We Train</div><p class="ws-text">Teachers, entrepreneurs, job seekers, and anyone who wants to earn income using AI tools.</p></div></div>
    <div class="ws-item"><div class="ws-icon"><svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="var(--gold)" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><path d="M2 3h6a4 4 0 0 1 4 4v14a3 3 0 0 0-3-3H2z"/><path d="M22 3h-6a4 4 0 0 0-4 4v14a3 3 0 0 1 3-3h7z"/></svg></div><div><div class="ws-title">How We Train</div><p class="ws-text">Live Telegram sessions with real exercises, real tools, and real results. Simple English, no jargon.</p></div></div>
    <div class="ws-item"><div class="ws-icon"><svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="var(--sage)" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><line x1="12" y1="1" x2="12" y2="23"/><path d="M17 5H9.5a3.5 3.5 0 0 0 0 7h5a3.5 3.5 0 0 1 0 7H6"/></svg></div><div><div class="ws-title">The Result</div><p class="ws-text">Participants leave with working skills and a clear income path using the AI tools they have been trained on.</p></div></div>
  </div>
  <p class="courses-label reveal">All Our Courses</p>
  <div class="hscroll"><div class="hcards">
    <div class="hcard reveal"><div class="hc-icon"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="var(--gold)" stroke-width="1.4" stroke-linecap="round" stroke-linejoin="round"><polyline points="22 12 18 12 15 21 9 3 6 12 2 12"/></svg></div><div class="hc-type">3-Day Telegram Training</div><h4 class="hc-title">AI Cash Blueprint</h4><p class="hc-desc">Our flagship intensive training showing Nigerian beginners exactly how to use AI tools to start earning online. No prior experience required.</p><div class="hc-price">From &#8358;15,000</div><a href="#signup" class="hc-cta">Join waitlist &#8594;</a></div>
    <div class="hcard reveal"><div class="hc-icon"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="var(--gold)" stroke-width="1.4" stroke-linecap="round" stroke-linejoin="round"><path d="M2 3h6a4 4 0 0 1 4 4v14a3 3 0 0 0-3-3H2z"/><path d="M22 3h-6a4 4 0 0 0-4 4v14a3 3 0 0 1 3-3h7z"/></svg></div><div class="hc-type">Beginner Level</div><h4 class="hc-title">Basic AI Training Programme</h4><p class="hc-desc">Covering AI fundamentals, key tools, content creation, image generation, and how to apply AI in everyday life and business.</p><div class="hc-price">From &#8358;25,000</div><a href="#contact" class="hc-cta">Enrol now &#8594;</a></div>
    <div class="hcard reveal"><div class="hc-icon"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="var(--gold)" stroke-width="1.4" stroke-linecap="round" stroke-linejoin="round"><polygon points="12 2 15.09 8.26 22 9.27 17 14.14 18.18 21.02 12 17.77 5.82 21.02 7 14.14 2 9.27 8.91 8.26 12 2"/></svg></div><div class="hc-type">Intermediate to Advanced</div><h4 class="hc-title">Advanced AI Training</h4><p class="hc-desc">Advanced prompting, AI business automation, monetisation strategies, and building AI-powered income streams.</p><div class="hc-price">From &#8358;45,000</div><a href="#contact" class="hc-cta">Enrol now &#8594;</a></div>
    <div class="hcard reveal"><div class="hc-icon"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="var(--gold)" stroke-width="1.4" stroke-linecap="round" stroke-linejoin="round"><rect x="2" y="7" width="20" height="14" rx="2"/><path d="M16 21V5a2 2 0 0 0-2-2h-4a2 2 0 0 0-2 2v16"/></svg></div><div class="hc-type">Institutional</div><h4 class="hc-title">AI for Schools &amp; Orgs</h4><p class="hc-desc">Tailored AI training workshops for secondary schools, tertiary institutions, and corporate teams across Nigeria.</p><div class="hc-price">Custom pricing</div><a href="#contact" class="hc-cta">Request proposal &#8594;</a></div>
    <div class="hcard reveal"><div class="hc-icon"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="var(--gold)" stroke-width="1.4" stroke-linecap="round" stroke-linejoin="round"><path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M23 21v-2a4 4 0 0 0-3-3.87"/><path d="M16 3.13a4 4 0 0 1 0 7.75"/></svg></div><div class="hc-type">Community</div><h4 class="hc-title">SmartAI Inner Circle</h4><p class="hc-desc">Monthly training, Q&amp;A sessions, and peer support to keep you growing and earning with AI tools every month.</p><div class="hc-price">Monthly subscription</div><a href="#signup" class="hc-cta">Join waitlist &#8594;</a></div>
  </div></div>
</section>

<!-- PREMIUM BRAND MANAGEMENT -->
<section id="premium">
  <div class="eyebrow reveal"><div class="eline" style="background:var(--gold)"></div><span class="etag" style="color:var(--gold)">Done For You</span></div>
  <h2 class="stitle reveal" style="color:#fff">Premium Brand <em style="color:var(--gold)">Management Services</em></h2>
  <p class="sbody reveal" style="color:rgba(255,255,255,.5);max-width:560px">Let us handle your brand presence completely while you focus on delivering your expertise. Professional, consistent, and results-driven.</p>
  <div class="prem-grid">
    <div class="prem-card reveal">
      <div class="pc-icon"><svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="var(--gold)" stroke-width="1.4" stroke-linecap="round" stroke-linejoin="round"><path d="M12 20h9"/><path d="M16.5 3.5a2.121 2.121 0 0 1 3 3L7 19l-4 1 1-4L16.5 3.5z"/></svg></div>
      <div class="pc-type">Full Service Package</div>
      <div class="pc-title">Premium Brand Management</div>
      <p class="pc-desc">Complete management of your personal brand including strategy, positioning, content direction, and brand voice development. We manage it all.</p>
      <div class="pc-price">&#8358;150,000<span class="pc-per">/ month</span></div>
      <button class="pc-cta" onclick="openModal('bookModal')">Get started &#8594;</button>
    </div>
    <div class="prem-card reveal">
      <div class="pc-icon"><svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="var(--gold)" stroke-width="1.4" stroke-linecap="round" stroke-linejoin="round"><path d="M22.54 6.42a2.78 2.78 0 0 0-1.95-1.96C18.88 4 12 4 12 4s-6.88 0-8.59.46a2.78 2.78 0 0 0-1.95 1.96A29 29 0 0 0 1 12a29 29 0 0 0 .46 5.58A2.78 2.78 0 0 0 3.41 19.6C5.12 20 12 20 12 20s6.88 0 8.59-.4a2.78 2.78 0 0 0 1.95-1.95A29 29 0 0 0 23 12a29 29 0 0 0-.46-5.58z"/><polygon points="9.75 15.02 15.5 12 9.75 8.98 9.75 15.02"/></svg></div>
      <div class="pc-type">Social Media Package</div>
      <div class="pc-title">Social Media Management</div>
      <p class="pc-desc">Full management of your social media platforms including content creation, scheduling, engagement, and monthly performance reports.</p>
      <div class="pc-price">&#8358;80,000<span class="pc-per">/ month</span></div>
      <button class="pc-cta" onclick="openModal('bookModal')">Get started &#8594;</button>
    </div>
    <div class="prem-card reveal">
      <div class="pc-icon"><svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="var(--gold)" stroke-width="1.4" stroke-linecap="round" stroke-linejoin="round"><path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"/><circle cx="12" cy="7" r="4"/></svg></div>
      <div class="pc-type">Personal Mentorship</div>
      <div class="pc-title">1-on-1 Mentorship on Personal Branding</div>
      <p class="pc-desc">Ongoing one-on-one mentorship with Coach Victoria to build your personal brand from scratch or take it to the next level with accountability and guidance.</p>
      <div class="pc-price" style="font-size:1.1rem">Custom pricing</div>
      <button class="pc-cta" onclick="openModal('bookModal')">Book consultation &#8594;</button>
    </div>
  </div>
</section>

<!-- BOOKING SESSIONS -->
<section id="booking">
  <div class="eyebrow reveal"><div class="eline"></div><span class="etag">Book a Session</span></div>
  <h2 class="stitle reveal">Work Directly With <em>Coach Victoria</em></h2>
  <p class="sbody reveal">Choose a session below and fill the form. Victoria will confirm your booking and send payment details within 24 hours.</p>
  <div class="booking-grid">
    <div class="booking-options">
      <div class="b-option active reveal" onclick="selectOption(this, 'Clarity Coaching Session (1hr)')">
        <div><div class="bo-title">Clarity Coaching Session</div><div class="bo-desc">1 hour intensive clarity session</div></div>
        <div><div class="bo-price">&#8358;20,000</div><div class="bo-per">/ 1 hour</div></div>
      </div>
      <div class="b-option reveal" onclick="selectOption(this, '1-on-1 Personal Branding Mentorship')">
        <div><div class="bo-title">Personal Branding Mentorship</div><div class="bo-desc">One-on-one ongoing mentorship</div></div>
        <div><div class="bo-price">Custom</div><div class="bo-per">pricing</div></div>
      </div>
      <div class="b-option reveal" onclick="selectOption(this, 'Premium Brand Management (&#8358;150,000/month)')">
        <div><div class="bo-title">Premium Brand Management</div><div class="bo-desc">Full brand management service</div></div>
        <div><div class="bo-price">&#8358;150,000</div><div class="bo-per">/ month</div></div>
      </div>
      <div class="b-option reveal" onclick="selectOption(this, 'Social Media Management (&#8358;80,000/month)')">
        <div><div class="bo-title">Social Media Management</div><div class="bo-desc">Full social media management</div></div>
        <div><div class="bo-price">&#8358;80,000</div><div class="bo-per">/ month</div></div>
      </div>
      <div class="b-option reveal" onclick="selectOption(this, 'Life Coaching Session')">
        <div><div class="bo-title">Life Coaching Session</div><div class="bo-desc">One-on-one life coaching</div></div>
        <div><div class="bo-price">From &#8358;40,000</div><div class="bo-per">per session</div></div>
      </div>
    </div>
    <div class="booking-form reveal">
      <h3 class="bf-title">Book a Session</h3>
      <p class="bf-sub">Fill your details and Victoria will respond within 24 hours with confirmation and payment link.</p>
      <div class="f2">
        <div class="fg"><label>First Name</label><input type="text" placeholder="e.g. Chioma"></div>
        <div class="fg"><label>Last Name</label><input type="text" placeholder="e.g. Okafor"></div>
      </div>
      <div class="fg"><label>Email Address</label><input type="email" placeholder="youremail@example.com"></div>
      <div class="fg"><label>WhatsApp Number</label><input type="tel" placeholder="+234..."></div>
      <div class="fg"><label>Selected Session</label><input type="text" id="selectedSession" value="Clarity Coaching Session (1hr)" placeholder="Session type"></div>
      <div class="fg"><label>Preferred Date</label><input type="date"></div>
      <div class="fg"><label>Tell me what you need</label><textarea placeholder="What are you hoping to achieve from this session?"></textarea></div>
      <button class="fsub" onclick="handleBookingForm()">Submit Booking Request</button>
    </div>
  </div>
</section>

<!-- PAYMENT INFO -->
<div id="payment-info">
  <h3 class="pay-title">Payment Options</h3>
  <p class="pay-sub">We accept multiple payment methods for your convenience. Payment details will be sent on booking confirmation.</p>
  <div class="pay-grid">
    <div class="pay-card reveal">
      <span class="pay-icon">
        <svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="var(--terra)" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><rect x="1" y="4" width="22" height="16" rx="2" ry="2"/><line x1="1" y1="10" x2="23" y2="10"/></svg>
      </span>
      <div class="pay-name">OPay</div><div class="pay-detail">Instant transfer</div>
    </div>
    <div class="pay-card reveal">
      <span class="pay-icon">
        <svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="var(--terra)" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><line x1="12" y1="1" x2="12" y2="23"/><path d="M17 5H9.5a3.5 3.5 0 0 0 0 7h5a3.5 3.5 0 0 1 0 7H6"/></svg>
      </span>
      <div class="pay-name">Bank Transfer</div><div class="pay-detail">All Nigerian banks</div>
    </div>
    <div class="pay-card reveal">
      <span class="pay-icon">
        <svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="var(--terra)" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"/></svg>
      </span>
      <div class="pay-name">WhatsApp Pay</div><div class="pay-detail">Via chat link</div>
    </div>
    <div class="pay-card reveal">
      <span class="pay-icon">
        <svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="var(--terra)" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><rect x="2" y="5" width="20" height="14" rx="2"/><path d="M2 10h20"/></svg>
      </span>
      <div class="pay-name">Flutterwave</div><div class="pay-detail">Card &amp; mobile money</div>
    </div>
    <div class="pay-card reveal">
      <span class="pay-icon">
        <svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="var(--terra)" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><path d="M20 7H4a2 2 0 0 0-2 2v6a2 2 0 0 0 2 2h16a2 2 0 0 0 2-2V9a2 2 0 0 0-2-2z"/><circle cx="12" cy="12" r="2"/></svg>
      </span>
      <div class="pay-name">Paystack</div><div class="pay-detail">Secure checkout</div>
    </div>
    <div class="pay-card reveal">
      <span class="pay-icon">
        <svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="var(--terra)" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07A19.5 19.5 0 0 1 4.69 12 19.79 19.79 0 0 1 1.61 3.42 2 2 0 0 1 3.58 1h3a2 2 0 0 1 2 1.72c.127.96.361 1.903.7 2.81a2 2 0 0 1-.45 2.11L7.91 8.06a16 16 0 0 0 6 6l.92-.92a2 2 0 0 1 2.11-.45c.907.339 1.85.573 2.81.7A2 2 0 0 1 22 16.92z"/></svg>
      </span>
      <div class="pay-name">USSD</div><div class="pay-detail">Any network</div>
    </div>
  </div>
</div>

<!-- LANDING PAGE CTA -->
<section id="lp-cta">
  <p class="timer-pre" style="color:rgba(255,255,255,.7)">Victoria&rsquo;s Signature Course</p>
  <h2 class="lp-title">Want to Create a Landing Page<br>That Actually <em style="font-style:italic;color:rgba(255,255,255,.8)">Converts?</em></h2>
  <p class="lp-sub">Grab Coach Victoria&rsquo;s course on how to build high-converting landing pages that turn visitors into paying clients. Step-by-step, practical, and built for the Nigerian market.</p>
  <button class="lp-btn" onclick="openModal('lpModal')">
    <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" y1="15" x2="12" y2="3"/></svg>
    Click Here to Get the Course
  </button>
</section>

<!-- EBOOKS -->
<section id="ebooks">
  <div class="eyebrow reveal"><div class="eline"></div><span class="etag">Digital Resources</span></div>
  <h2 class="stitle reveal">Grab My <em>Ebooks</em></h2>
  <p class="sbody reveal" style="max-width:500px">Practical, no-fluff guides written in Coach Victoria's signature voice to help you grow, show up, and earn.</p>

  <div class="reveal" style="margin-top:3rem;background:#fff;border:1.5px solid rgba(0,0,0,0.08);border-radius:8px;padding:4rem 2rem;text-align:center;max-width:520px;margin-left:auto;margin-right:auto;box-shadow:0 8px 40px rgba(0,0,0,0.06)">
    <svg width="64" height="64" viewBox="0 0 24 24" fill="none" stroke="var(--terra)" stroke-width="1.2" stroke-linecap="round" stroke-linejoin="round" style="margin-bottom:1.5rem">
      <path d="M4 19.5A2.5 2.5 0 0 1 6.5 17H20"/>
      <path d="M6.5 2H20v20H6.5A2.5 2.5 0 0 1 4 19.5v-15A2.5 2.5 0 0 1 6.5 2z"/>
      <path d="M8 7h8M8 11h6"/>
    </svg>
    <h3 style="font-family:'Playfair Display',serif;font-size:1.6rem;font-weight:500;margin-bottom:.8rem;color:var(--deep)">Want to Get All My Books?</h3>
    <p style="font-size:.95rem;color:var(--mid);line-height:1.8;font-weight:300;margin-bottom:2rem">From personal branding to implementation strategies, each book is packed with practical wisdom to help you grow, earn, and show up powerfully.</p>
    <a href="https://queenbranding616-dot.github.io/Landing-Page/" target="_blank" class="btn-dark" style="display:inline-flex">Click Here to Get the Books &rarr;</a>
  </div>
</section>

<!-- TESTIMONIALS -->
<section id="testimonials" style="background:var(--blush)">
  <div style="text-align:center;max-width:520px;margin:0 auto">
    <div class="eyebrow reveal" style="justify-content:center"><div class="eline"></div><span class="etag">What People Say</span></div>
    <h2 class="stitle reveal">Real Words from <em>Real People</em></h2>
  </div>
  <div class="tgrid">
    <div class="tcard reveal"><div class="tq">&ldquo;</div><div class="tstar">&#9733;&#9733;&#9733;&#9733;&#9733;</div><p class="ttext">Thank you so much Coach Victoria for helping me build my brand online. You changed everything for me.</p><div class="tauthor"><div class="tav">MK</div><div><div class="tname">Mercy Kure</div><div class="trole">Branding Client</div></div></div></div>
    <div class="tcard reveal"><div class="tq">&ldquo;</div><div class="tstar">&#9733;&#9733;&#9733;&#9733;&#9733;</div><p class="ttext">I went from a confused lady to gaining clarity with your book, Personal Branding Blueprint. I now know exactly who I am and what I stand for.</p><div class="tauthor"><div class="tav">BI</div><div><div class="tname">Blessing Idan</div><div class="trole">Personal Branding Blueprint Reader</div></div></div></div>
    <div class="tcard reveal"><div class="tq">&ldquo;</div><div class="tstar">&#9733;&#9733;&#9733;&#9733;&#9733;</div><p class="ttext">Coach Victoria is a blessing to me. You helped me understand how to launch my coaching brand online. I recommend her to everyone who wants to grow.</p><div class="tauthor"><div class="tav">CD</div><div><div class="tname">Chidimma</div><div class="trole">Coaching Client</div></div></div></div>
  </div>
</section>

<!-- SIGNUP -->
<section id="signup" style="background:var(--terra);color:#fff;text-align:center">
  <div class="eyebrow reveal" style="justify-content:center"><div class="eline" style="background:rgba(255,255,255,.35)"></div><span class="etag" style="color:rgba(255,255,255,.65)">Join the Community</span></div>
  <h2 class="stitle reveal" style="color:#fff">Be the First to Know.<br><em style="color:rgba(255,255,255,.75)">Never Miss a Training.</em></h2>
  <p class="sbody reveal" style="color:rgba(255,255,255,.7);max-width:420px;margin:0 auto">Drop your details below and get early access to trainings, free resources, and exclusive offers.</p>
  <div class="sform reveal">
    <input type="text" class="sinput" id="sname" placeholder="Your full name">
    <input type="email" class="sinput" id="semail" placeholder="Your email address">
    <button class="sbtn" onclick="handleSignup()">Join Now</button>
  </div>
  <p class="snote">No spam. Unsubscribe anytime.</p>
</section>

<!-- CONTACT -->
<section id="contact">
  <div>
    <div class="eyebrow reveal"><div class="eline"></div><span class="etag">Get In Touch</span></div>
    <h2 class="stitle reveal">Let&rsquo;s Work <em>Together</em></h2>
    <p class="sbody reveal" style="max-width:420px">Whether you want to book a session, enquire about training, or invite me to speak &mdash; I would love to hear from you.</p>
    <div style="margin-top:2.5rem">
      <div class="ci reveal"><div class="ci-icon"><svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="var(--terra)" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"><path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z"/><circle cx="12" cy="10" r="3"/></svg></div><div><div class="ci-label">Location</div><div class="ci-val">Nigeria &mdash; Available Online Nationwide</div></div></div>
      <div class="ci reveal"><div class="ci-icon"><svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="var(--terra)" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"><path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"/><polyline points="22,6 12,13 2,6"/></svg></div><div><div class="ci-label">Email</div><div class="ci-val"><a href="/cdn-cgi/l/email-protection" class="__cf_email__" data-cfemail="86eee3eaeae9c6f0efe5f2e9f4efe7e7e2e7e8e9a8e5e9eb">[email&#160;protected]</a></div></div></div>
      <div class="ci reveal"><div class="ci-icon"><svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="var(--terra)" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"><path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07A19.5 19.5 0 0 1 4.69 12 19.79 19.79 0 0 1 1.61 3.42 2 2 0 0 1 3.58 1h3a2 2 0 0 1 2 1.72 12.84 12.84 0 0 0 .7 2.81 2 2 0 0 1-.45 2.11L7.91 8.06a16 16 0 0 0 6 6l.92-.92a2 2 0 0 1 2.11-.45 12.84 12.84 0 0 0 2.81.7A2 2 0 0 1 22 16.92z"/></svg></div><div><div class="ci-label">WhatsApp</div><div class="ci-val"><a href="https://wa.me/message/GLOOWVVOJ66PF1" target="_blank">+234 706 264 1488</a></div></div></div>
    </div>
    <div class="csoc reveal">
      <a href="https://wa.me/message/GLOOWVVOJ66PF1" target="_blank" class="csl"><svg width="11" height="11" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"/></svg> WhatsApp</a>
      <a href="https://www.instagram.com/brandingqueen34?igsh=b2U5anVlOXhkcGFo" target="_blank" class="csl"><svg width="11" height="11" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="2" y="2" width="20" height="20" rx="5"/><path d="M16 11.37A4 4 0 1 1 12.63 8 4 4 0 0 1 16 11.37z"/><line x1="17.5" y1="6.5" x2="17.51" y2="6.5"/></svg> Instagram</a>
      <a href="https://www.facebook.com/share/1AtecfF8Q6/" target="_blank" class="csl"><svg width="11" height="11" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M18 2h-3a5 5 0 0 0-5 5v3H7v4h3v8h4v-8h3l1-4h-4V7a1 1 0 0 1 1-1h3z"/></svg> Facebook</a>
      <a href="https://t.me/+2347062641488" target="_blank" class="csl"><svg width="11" height="11" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="22" y1="2" x2="11" y2="13"/><polygon points="22 2 15 22 11 13 2 9 22 2"/></svg> Telegram</a>
    </div>
  </div>
  <div class="cform reveal">
    <h3 style="font-family:'Playfair Display',serif;font-size:1.5rem;margin-bottom:.4rem;font-weight:400">Send a Message</h3>
    <p style="font-size:.82rem;color:var(--mid);margin-bottom:1.8rem;font-weight:300">I will respond within 24 hours.</p>
    <div class="f2">
      <div class="fg"><label>First Name</label><input type="text" placeholder="e.g. Chioma"></div>
      <div class="fg"><label>Last Name</label><input type="text" placeholder="e.g. Okafor"></div>
    </div>
    <div class="fg"><label>Email</label><input type="email" placeholder="youremail@example.com"></div>
    <div class="fg"><label>WhatsApp</label><input type="tel" placeholder="+234..."></div>
    <div class="fg"><label>I am interested in</label>
      <select><option>Personal Branding Coaching</option><option>AI Cash Blueprint Training</option><option>Life Coaching Sessions</option><option>Landing Page Creation</option><option>Premium Brand Management</option><option>Social Media Management</option><option>Speaking / Workshop Booking</option><option>Other</option></select>
    </div>
    <div class="fg"><label>Message</label><textarea placeholder="Tell me what you need..."></textarea></div>
    <button class="fsub" onclick="handleContact()">Send Message</button>
  </div>
</section>

<!-- STRONG CTA BOTTOM -->
<section id="final-cta" style="background:var(--deep);color:#fff;text-align:center;padding:6rem 5vw;position:relative;overflow:hidden">
  <div style="position:absolute;inset:0;background:radial-gradient(circle at 50% 50%,rgba(184,92,56,0.25) 0%,transparent 65%);pointer-events:none"></div>
  <div style="position:relative;z-index:1">
    <div class="eyebrow reveal" style="justify-content:center"><div class="eline" style="background:var(--gold)"></div><span class="etag" style="color:var(--gold)">Take Action Now</span></div>
    <h2 class="stitle reveal" style="color:#fff;font-size:clamp(2.2rem,4vw,3.5rem)">Your Brand Has Been<br><em style="color:var(--gold)">Waiting Long Enough.</em></h2>
    <p class="sbody reveal" style="color:rgba(255,255,255,0.7);max-width:500px;margin:0 auto 2.5rem">Every day you wait is a day someone else takes the spot that belongs to you. Grab an ebook, book a session, or reach out right now. The next level is one decision away.</p>
    <div style="display:flex;gap:1rem;justify-content:center;flex-wrap:wrap" class="reveal">
      <a href="https://queenbranding616-dot.github.io/Landing-Page/" target="_blank" class="btn-dark" style="background:var(--gold);color:var(--deep);font-weight:700;padding:1rem 2.4rem;font-size:.8rem">Get My Ebooks &rarr;</a>
      <a href="#contact" class="btn-outline" style="border-color:rgba(255,255,255,0.3);color:#fff;padding:1rem 2.4rem;font-size:.8rem">Book a Session with Victoria</a>
    </div>
    <p class="reveal" style="margin-top:2rem;font-size:.75rem;color:rgba(255,255,255,0.4);letter-spacing:.08em">Join 2,500+ people already building with Coach Victoria</p>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div class="f-grid">
    <div class="f-brand">
      <h3>Victoria Adano</h3>
      <p>Personal Branding Expert &middot; AI Trainer &middot; TEDx Speaker &middot; Life Coach. Helping Nigerians build powerful brands and earn from their God-given gifts.</p>
      <div class="fi-row">
        <a href="https://wa.me/message/GLOOWVVOJ66PF1" target="_blank" class="fi"><svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"/></svg></a>
        <a href="https://www.instagram.com/brandingqueen34?igsh=b2U5anVlOXhkcGFo" target="_blank" class="fi"><svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><rect x="2" y="2" width="20" height="20" rx="5"/><path d="M16 11.37A4 4 0 1 1 12.63 8 4 4 0 0 1 16 11.37z"/><line x1="17.5" y1="6.5" x2="17.51" y2="6.5"/></svg></a>
        <a href="https://www.facebook.com/share/1AtecfF8Q6/" target="_blank" class="fi"><svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><path d="M18 2h-3a5 5 0 0 0-5 5v3H7v4h3v8h4v-8h3l1-4h-4V7a1 1 0 0 1 1-1h3z"/></svg></a>
        <a href="https://t.me/+2347062641488" target="_blank" class="fi"><svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><line x1="22" y1="2" x2="11" y2="13"/><polygon points="22 2 15 22 11 13 2 9 22 2"/></svg></a>
      </div>
    </div>
    <div class="fcol"><h4>Leadway Branding</h4><ul><li><a href="#leadway-branding">Personal Branding</a></li><li><a href="#leadway-branding">Landing Pages</a></li><li><a href="#leadway-branding">Brand Storytelling</a></li><li><a href="#leadway-branding">Speaking</a></li></ul></div>
    <div class="fcol"><h4>Leadway Coaching</h4><ul><li><a href="#leadway-coaching">Clarity Session</a></li><li><a href="#leadway-coaching">Life Coaching</a></li><li><a href="#leadway-coaching">Corporate Coaching</a></li><li><a href="#ebooks">Ebooks</a></li></ul></div>
    <div class="fcol"><h4>SmartAI Academy</h4><ul><li><a href="#smartai">AI Cash Blueprint</a></li><li><a href="#smartai">Basic AI Training</a></li><li><a href="#smartai">Advanced Training</a></li><li><a href="#premium">Premium Services</a></li></ul></div>
  </div>
  <div class="f-bottom">
    <p>&copy; 2026 Victoria Adano &nbsp;&middot;&nbsp; All Rights Reserved &nbsp;&middot;&nbsp; <span>LCC &mdash; The Branding Queen</span></p>
    <p>Simple. Unique. Built for Impact.</p>
  </div>
</footer>

<script data-cfasync="false" src="/cdn-cgi/scripts/5c5dd728/cloudflare-static/email-decode.min.js"></script><script>
// Mobile nav
function openDrawer(){document.getElementById('drawer').classList.add('open');document.body.style.overflow='hidden'}
function closeDrawer(){document.getElementById('drawer').classList.remove('open');document.body.style.overflow=''}

// Scroll reveal
const obs=new IntersectionObserver(e=>{e.forEach(el=>{if(el.isIntersecting){el.target.classList.add('visible');obs.unobserve(el.target)}})},{threshold:0.08});
document.querySelectorAll('.reveal').forEach(el=>obs.observe(el));

// Slider
let currentSlide=0;const totalSlides=3;
function updateSlider(){
  document.getElementById('slidesTrack').style.transform=`translateX(-${currentSlide*100}%)`;
  document.querySelectorAll('.snav-dot').forEach((d,i)=>d.classList.toggle('active',i===currentSlide));
}
function moveSlide(d){currentSlide=(currentSlide+d+totalSlides)%totalSlides;updateSlider()}
function goSlide(i){currentSlide=i;updateSlider()}
setInterval(()=>moveSlide(1),5000);

// Countdown timer - set target date (30 days from now)
const targetDate=new Date();targetDate.setDate(targetDate.getDate()+30);
function updateTimer(){
  const now=new Date();const diff=targetDate-now;
  if(diff<=0){document.getElementById('countdown').innerHTML='<p style="color:var(--gold);font-size:1.2rem">Training is Live!</p>';return}
  const d=Math.floor(diff/86400000);
  const h=Math.floor((diff%86400000)/3600000);
  const m=Math.floor((diff%3600000)/60000);
  const s=Math.floor((diff%60000)/1000);
  document.getElementById('cd-days').textContent=String(d).padStart(2,'0');
  document.getElementById('cd-hours').textContent=String(h).padStart(2,'0');
  document.getElementById('cd-mins').textContent=String(m).padStart(2,'0');
  document.getElementById('cd-secs').textContent=String(s).padStart(2,'0');
}
updateTimer();setInterval(updateTimer,1000);

// Modal
function openModal(id){document.getElementById(id).classList.add('open');document.body.style.overflow='hidden'}
function closeModal(id){document.getElementById(id).classList.remove('open');document.body.style.overflow=''}
document.querySelectorAll('.modal-bg').forEach(m=>m.addEventListener('click',e=>{if(e.target===m)closeModal(m.id)}));

// Booking options
function selectOption(el,val){
  document.querySelectorAll('.b-option').forEach(b=>b.classList.remove('active'));
  el.classList.add('active');
  document.getElementById('selectedSession').value=val;
}

// Forms
function handleBooking(){alert('Thank you! Victoria will confirm your booking within 24 hours.');closeModal('bookModal')}
function handleBookingForm(){alert('Booking request submitted! Victoria will be in touch within 24 hours.')}
function handleLP(){alert('Thank you! Your payment link will be sent to your WhatsApp shortly.');closeModal('lpModal')}
function handleSignup(){
  const n=document.getElementById('sname').value.trim();
  const e=document.getElementById('semail').value.trim();
  if(!n||!e){alert('Please enter your name and email.');return}
  alert('Welcome, '+n+'! You are on the list. Watch your email for updates from Coach Victoria.');
  document.getElementById('sname').value='';
  document.getElementById('semail').value='';
}

// Contact form
function handleContact(){alert('Message sent! Victoria will get back to you within 24 hours.');}

// Navbar scroll effect
window.addEventListener('scroll',()=>{
  const nav=document.querySelector('nav');
  if(window.scrollY>50){nav.style.boxShadow='0 4px 30px rgba(0,0,0,0.1)'}
  else{nav.style.boxShadow='none'}
});
</script>
</body>
</html>
 Landing-Pagesmartai
