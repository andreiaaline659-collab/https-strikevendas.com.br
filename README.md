
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#09090c">
<meta name="description" content="FREEARD OFC — Loja de produtos digitais.">
<title>FREEARD OFC</title>
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
<style>
:root{--bg:#09090c;--panel:#111115;--panel2:#17171d;--line:rgba(255,255,255,.09);--red:#d91f32;--red2:#ef3043;--text:#f5f3f5;--muted:#96919a;--green:#49c28b}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{margin:0;background:var(--bg);color:var(--text);font-family:Inter,Arial,Helvetica,sans-serif;-webkit-font-smoothing:antialiased}
body.modal-open{overflow:hidden}
button,input,textarea{font:inherit}
button:focus-visible,input:focus-visible,textarea:focus-visible{outline:2px solid #fff;outline-offset:3px}
.announcement{min-height:38px;padding:7px 12px;display:flex;align-items:center;justify-content:center;gap:8px;text-align:center;background:linear-gradient(100deg,#991324,#d91f32,#991324);font-size:10px;font-weight:800;line-height:1.4}
.announcement svg{width:17px;height:17px;flex:none}
.header-shell{position:sticky;top:0;z-index:20;background:rgba(9,9,12,.97);border-bottom:1px solid var(--line);backdrop-filter:blur(14px)}
header{max-width:1160px;margin:auto;padding:10px 16px;display:flex;align-items:center;justify-content:space-between;gap:12px}
.brand{display:flex;align-items:center;gap:9px;min-width:0}
.avatar{width:39px;height:39px;flex:none;overflow:hidden;border:1px solid var(--line);border-radius:10px;background:var(--panel2)}
.avatar img{width:100%;height:100%;display:block;object-fit:cover}
.brand-name{display:flex;align-items:center;gap:5px;white-space:nowrap;font-size:14px;font-weight:850}
.verified-badge{width:16px;height:16px;flex:none}
.brand-sub{margin-top:3px;color:var(--muted);font-size:8px;letter-spacing:.65px}
.header-actions{display:flex;align-items:center;gap:7px}
.icon-button,.login-button{height:38px;min-width:38px;display:inline-flex;align-items:center;justify-content:center;border:1px solid var(--line);border-radius:9px;color:#fff;background:#121216;cursor:pointer}
.icon-button svg{width:18px;height:18px;fill:none;stroke:currentColor;stroke-width:1.8;stroke-linecap:round;stroke-linejoin:round}
.cart-button{background:var(--red);border-color:var(--red)}
.login-button{width:auto;padding:0 13px;font-size:11px;font-weight:750}
main{max-width:1160px;margin:auto;padding:24px 16px 38px}
.intro{margin:0 2px 17px}
.section-topline{display:flex;align-items:center;justify-content:space-between;gap:10px;margin-bottom:7px}
.eyebrow{color:#e49aa2;font-size:9px;font-weight:800;letter-spacing:1.1px;text-transform:uppercase}
.catalog-count{color:var(--muted);font-size:9px}
.section-heading h2{margin:0;font-size:clamp(17px,2.5vw,22px);font-weight:850;line-height:1.3;text-transform:uppercase}
.section-heading p{margin:6px 0 0;color:var(--muted);font-size:11px;line-height:1.5}
.section-mark{width:38px;height:2px;margin-top:12px;border-radius:10px;background:var(--red)}
.products{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:13px}
.card{min-width:0;overflow:hidden;border:1px solid var(--line);border-radius:11px;background:#101014;transition:border-color .18s,transform .18s}
.card:hover{border-color:rgba(217,31,50,.5);transform:translateY(-2px)}
.image-wrap{position:relative;aspect-ratio:1.55/1;overflow:hidden;background:#17151a;border-bottom:1px solid var(--line)}
.product-image{width:100%;height:100%;display:block;object-fit:cover}
.image-placeholder{position:absolute;inset:0;display:flex;align-items:center;justify-content:center;flex-direction:column;gap:7px;padding:10px;text-align:center;background:radial-gradient(circle at 50% 40%,#29151b,#111115 75%)}
.image-placeholder[hidden]{display:none}
.placeholder-symbol{font-size:23px}
.image-placeholder strong{font-size:11px;overflow-wrap:anywhere}
.image-placeholder small{color:#c7a4a8;font-size:9px}
.info{padding:10px 11px 11px;display:flex;flex-direction:column;min-height:158px}
.name{min-height:2.65em;font-size:11px;font-weight:750;line-height:1.4;display:-webkit-box;-webkit-line-clamp:2;-webkit-box-orient:vertical;overflow:hidden;overflow-wrap:anywhere;text-transform:uppercase;color:#eeeaf0}
.price-line{display:flex;align-items:center;flex-wrap:wrap;gap:7px;margin-top:8px;min-height:15px}
.old{color:#85818a;font-size:10px;text-decoration:line-through}
.offer-line{display:flex;align-items:baseline;gap:8px;flex-wrap:wrap;margin-top:2px}
.discount{display:inline-flex;align-items:center;padding:2px 6px;border-radius:4px;background:rgba(73,194,139,.12);border:1px solid rgba(73,194,139,.25);color:#63d5a1;font-size:11px;font-weight:750;white-space:nowrap}
.price{color:#f5f2f4;font-size:16px;font-weight:750;letter-spacing:-.3px}
.pix{margin-top:4px;color:var(--muted);font-size:9px}
.buttons{display:flex;margin-top:auto;padding-top:11px}
.buy{width:100%;min-height:37px;display:flex;align-items:center;justify-content:center;gap:7px;border:0;border-radius:7px;color:#fff;background:var(--red);font-size:10px;font-weight:800;cursor:pointer;transition:background .18s,transform .18s}
.buy:hover{background:var(--red2)}
.buy:active{transform:scale(.985)}
.buy svg{width:16px;height:16px;fill:none;stroke:currentColor;stroke-width:1.8;stroke-linecap:round;stroke-linejoin:round}
.status-message{grid-column:1/-1;padding:25px 14px;color:var(--muted);text-align:center;border:1px dashed rgba(255,255,255,.15);border-radius:10px;font-size:12px}
footer{padding:24px 14px;color:#77727b;text-align:center;font-size:10px;line-height:1.7;border-top:1px solid var(--line)}

/* Checkout */
.modal-backdrop{position:fixed;inset:0;z-index:100;display:none;align-items:flex-start;justify-content:center;padding:12px;background:rgba(0,0,0,.84);backdrop-filter:blur(8px);overflow-y:auto}
.modal-backdrop.visible{display:flex}
.checkout-panel{position:relative;width:min(100%,450px);max-height:calc(100dvh - 36px);display:flex;flex-direction:column;margin:18px auto 35px;overflow:hidden;border:1px solid rgba(255,255,255,.11);border-radius:16px;background:#101014;box-shadow:0 24px 80px rgba(0,0,0,.6)}
.close-modal{position:absolute;top:13px;right:13px;z-index:5;width:34px;height:34px;border:1px solid var(--line);border-radius:9px;color:#fff;background:#1b1b21;font-size:20px;cursor:pointer}
.progress-bar{position:relative;flex:none;display:flex;align-items:center;justify-content:center;gap:0;padding:22px 20px 12px}
.progress-step{position:relative;z-index:2;display:flex;flex:1;flex-direction:column;align-items:center;gap:6px}
.progress-dot{width:23px;height:23px;display:flex;align-items:center;justify-content:center;border:2px solid #3a3a45;border-radius:50%;background:#292930;color:#888;font-size:10px;font-weight:800}
.progress-step.active .progress-dot{border-color:var(--red);background:var(--red);color:#fff}
.progress-step.done .progress-dot{border-color:#2eaa70;background:#2eaa70;color:#fff}
.progress-label{color:#777;font-size:10px;font-weight:650}
.progress-step.active .progress-label{color:#fff}
.progress-step.done .progress-label{color:#69d5a0}
.progress-line{position:absolute;top:33px;left:18%;right:18%;height:2px;background:#292930}
.progress-line-fill{width:0;height:100%;background:var(--red);transition:width .3s}
.checkout-screen{display:none;padding:7px 21px 23px}
.checkout-screen.active{display:block}
.checkout-title{margin:0 0 5px;font-size:19px;font-weight:850;letter-spacing:-.3px}
.checkout-subtitle{margin:0 0 17px;color:var(--muted);font-size:11px;line-height:1.5}
.cart-product{display:flex;gap:12px;margin-bottom:15px;padding:12px;border:1px solid var(--line);border-radius:11px;background:#17171d}
.cart-product-img{width:66px;height:66px;flex:none;border-radius:8px;object-fit:cover;background:#222}
.cart-product-info{flex:1;min-width:0}
.cart-product-name{font-size:12px;font-weight:750;line-height:1.4;overflow:hidden;display:-webkit-box;-webkit-line-clamp:2;-webkit-box-orient:vertical}
.cart-product-meta{margin-top:4px;color:var(--muted);font-size:10px}
.cart-product-price{margin-top:6px;font-size:15px;font-weight:850}
.payment-method{display:flex;align-items:center;gap:10px;margin-bottom:15px;padding:11px 13px;border:1px solid rgba(217,31,50,.4);border-radius:10px;background:rgba(217,31,50,.07)}
.payment-method-icon{width:30px;height:30px;display:flex;align-items:center;justify-content:center;border-radius:7px;background:var(--red);color:#fff;font-size:10px;font-weight:900}
.payment-method-text strong{display:block;font-size:12px}
.payment-method-text span{color:var(--muted);font-size:10px}
.field-group{margin-bottom:11px}
.field-label{display:block;margin-bottom:6px;color:#ddd8df;font-size:10px;font-weight:750}
.email-input{width:100%;height:43px;padding:0 12px;border:1px solid rgba(255,255,255,.13);border-radius:8px;color:#fff;background:#09090c;font-size:12px}
.email-input:focus{border-color:var(--red);outline:none}
.email-input::placeholder{color:#68636d}
.form-error{min-height:16px;margin:6px 0;color:#ff8995;font-size:10px}
.primary-btn{width:100%;min-height:45px;display:flex;align-items:center;justify-content:center;gap:8px;border:0;border-radius:9px;color:#fff;background:var(--red);font-size:12px;font-weight:850;cursor:pointer}
.primary-btn:hover{background:var(--red2)}
.primary-btn:disabled{opacity:.55;cursor:not-allowed}
.secondary-btn{width:100%;min-height:41px;margin-top:9px;border:1px solid rgba(255,255,255,.13);border-radius:9px;color:#fff;background:#1a1a20;font-size:11px;font-weight:750;cursor:pointer}
.pix-timer{text-align:center;margin:3px 0 13px;color:#e5b5b9;font-size:12px;font-weight:800;letter-spacing:.6px}
.qr-box{width:fit-content;margin:0 auto 14px;padding:13px;border-radius:12px;background:#fff}
#pixQr{display:flex;align-items:center;justify-content:center;min-width:200px;min-height:200px}
#pixQr img,#pixQr canvas{display:block;max-width:200px;height:auto}
.pix-copy-row{display:flex;flex-direction:column;gap:8px;margin-bottom:7px}
.pix-code{width:100%;min-width:0;min-height:58px;resize:none;padding:9px;border:1px solid var(--line);border-radius:8px;color:#e9e5eb;background:#09090c;font-size:10px;line-height:1.4;overflow-wrap:anywhere}
.copy-btn{min-height:43px;flex:none;border:1px solid rgba(255,255,255,.1);border-radius:8px;background:#1b1b21;color:#fff;font-size:11px;font-weight:800;cursor:pointer}
.copy-btn:hover{background:#292930}
.copy-feedback{min-height:17px;margin-bottom:10px;color:var(--green);font-size:10px}
.order-resume{margin-bottom:14px;padding:13px;border:1px solid var(--line);border-radius:10px;background:#17171d}
.order-resume-row{display:flex;justify-content:space-between;gap:12px;margin-bottom:8px;font-size:11px}
.order-resume-row:last-child{margin-bottom:0}
.order-resume-label{color:var(--muted)}
.order-resume-value{max-width:65%;text-align:right;font-weight:700;overflow-wrap:anywhere}
.order-resume-total{display:flex;justify-content:space-between;align-items:center;margin-top:10px;padding-top:10px;border-top:1px solid var(--line)}
.order-resume-total span{color:var(--muted);font-size:11px}
.order-resume-total strong{font-size:18px}
.how-to-pay{margin-bottom:13px;padding:12px 14px;border:1px solid var(--line);border-radius:10px;background:#17171d}
.how-to-pay h4{margin:0 0 8px;font-size:11px}
.how-to-pay ol{margin:0;padding-left:17px;color:var(--muted);font-size:10px;line-height:1.65}

/* Só a tela Pix recebe conteúdo rolável e barra fixa inferior.
   O layout da tela do carrinho permanece igual. */
#screenPayment.active{display:flex;flex:1;flex-direction:column;min-height:0;overflow:hidden;padding-bottom:0}
.payment-content{flex:1;min-height:0;overflow-y:auto;overscroll-behavior:contain;padding:7px 21px 16px}
.payment-sticky{flex:none;padding:12px 21px 16px;border-top:1px solid rgba(255,255,255,.11);background:rgba(12,12,15,.98);box-shadow:0 -8px 22px rgba(0,0,0,.28)}
.sticky-total{display:flex;align-items:center;justify-content:space-between;gap:12px;margin-bottom:10px;color:#d4d0d6;font-size:12px}
.sticky-total strong{color:#fff;font-size:17px;font-weight:850}
.payment-sticky .primary-btn{min-height:46px;font-size:13px}
.waiting-note{margin-top:9px;color:#e5b95e;text-align:center;font-size:11px;line-height:1.45}
.payment-sticky .secondary-btn{margin-top:8px}
@media(max-width:480px){
 .announcement{font-size:9px;gap:7px;padding:6px 8px}
 header{padding:8px 10px}.avatar{width:35px;height:35px}.brand{gap:8px}
 .brand-name{font-size:12px}.brand-sub{font-size:7px}.header-actions{gap:5px}
 .icon-button,.login-button{height:35px;min-width:35px}.login-button{min-width:55px;padding:0 8px;font-size:10px}
 main{padding:18px 11px 28px}.products{gap:10px}.info{min-height:151px;padding:9px}
 .name{font-size:10px;min-height:2.8em}.old{font-size:9px}.discount{font-size:10px;padding:2px 5px}
 .price{font-size:14px}.pix{font-size:8px}.buy{min-height:35px;font-size:9px}
 .section-heading h2{font-size:16px}
 .modal-backdrop{align-items:stretch;padding:0}
 .checkout-panel{width:100%;height:100dvh;max-height:100dvh;margin:0;border-radius:0}
 .checkout-screen{padding:6px 16px 19px}
 #screenPayment.active{padding:0}
 .payment-content{padding:7px 16px 16px}
 .payment-sticky{padding:11px 16px calc(12px + env(safe-area-inset-bottom))}
}
@media(min-width:700px){
 .products{grid-template-columns:repeat(3,minmax(0,1fr));gap:16px}
 .info{min-height:166px;padding:12px}
 .name{font-size:12px}
 .price{font-size:16px}
 .buy{min-height:39px;font-size:11px}
}
@media(min-width:1000px){.products{grid-template-columns:repeat(4,minmax(0,1fr))}}
@media(prefers-reduced-motion:reduce){*,*::before,*::after{transition:none!important;scroll-behavior:auto!important}}
</style>
</head>
<body>
<div class="announcement">
 <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M12 2.2 14.4 3l2.5-.2 1.2 2.2 2.2 1.2-.2 2.5.8 2.3-.8 2.4.2 2.5-2.2 1.2-1.2 2.2-2.5-.2-2.4.8-2.4-.8-2.5.2-1.2-2.2-2.2-1.2.2-2.5-.8-2.4.8-2.3-.2-2.5 2.2-1.2 1.2-2.2 2.5.2L12 2.2Z" fill="#fff"/><path d="m8.2 12.1 2.5 2.5 5.2-5.3" fill="none" stroke="#d51b30" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/></svg>
 <span>VENDEDOR VERIFICADO • TODOS OS XIT SÃO PERMANENTES!<br>SE NÃO FUNCIONAR, REEMBOLSO DO DINHEIRO!</span>
</div>
<div class="header-shell"><header>
 <div class="brand">
  <div class="avatar"><img src="https://i.postimg.cc/9FFyk8pg/Screenshot-2026-11-14-22-33-09-484-com-instagram-android.jpg" alt="FREEARD OFC"></div>
  <div><div class="brand-name">FREEARD OFC
   <svg class="verified-badge" viewBox="0 0 48 48" aria-label="Verificado"><path d="M24 2 L29 7 L36 5 L39 12 L46 16 L43 24 L46 32 L39 36 L36 43 L29 41 L24 46 L19 41 L12 43 L9 36 L2 32 L5 24 L2 16 L9 12 L12 5 L19 7 Z" fill="#1877F2"/><path d="M14 24 L21 31 L35 17" fill="none" stroke="#fff" stroke-width="4.5" stroke-linecap="round" stroke-linejoin="round"/></svg>
  </div><div class="brand-sub">LOJA DE PRODUTOS DIGITAIS</div></div>
 </div>
 <div class="header-actions">
  <button class="icon-button" type="button" aria-label="Pesquisar" onclick="searchNotice()"><svg viewBox="0 0 24 24"><circle cx="10.8" cy="10.8" r="6.8"/><path d="m16 16 5 5"/></svg></button>
  <button class="icon-button cart-button" type="button" aria-label="Carrinho" onclick="cartNotice()"><svg viewBox="0 0 24 24"><circle cx="9" cy="20" r="1.4"/><circle cx="18" cy="20" r="1.4"/><path d="M2.5 3h2l2.2 12.1a2 2 0 0 0 2 1.6h9.1a2 2 0 0 0 1.9-1.5L21 8H6"/></svg></button>
  <button class="login-button" type="button" onclick="alert('Área de login em breve!')">Entrar</button>
 </div>
</header></div>
<main>
 <div class="intro">
  <div class="section-topline"><span class="eyebrow">FREEARD OFC · LOJA OFICIAL</span><span class="catalog-count">Produtos digitais</span></div>
  <div class="section-heading"><h2>👇 ANDROID HS SAFE PARA PRINCIPAL 👇</h2><p>Confira os produtos disponíveis e escolha o seu.</p><div class="section-mark"></div></div>
 </div>
 <section class="products" id="products" aria-live="polite"><div class="status-message">Carregando produtos...</div></section>
</main>
<footer>© 2026 FREEARD OFC — Todos os direitos reservados.</footer>

<div class="modal-backdrop" id="checkoutModal" role="dialog" aria-modal="true" aria-label="Finalizar compra" onclick="backdropClose(event)">
 <section class="checkout-panel">
  <button class="close-modal" type="button" aria-label="Fechar" onclick="closeCheckout()">×</button>
  <div class="progress-bar">
   <div class="progress-line"><div class="progress-line-fill" id="progressFill"></div></div>
   <div class="progress-step active" id="step1"><div class="progress-dot">1</div><div class="progress-label">Pedido</div></div>
   <div class="progress-step" id="step2"><div class="progress-dot">2</div><div class="progress-label">Pagamento</div></div>
   <div class="progress-step" id="step3"><div class="progress-dot">3</div><div class="progress-label">Entrega</div></div>
  </div>
  <div class="checkout-screen active" id="screenCart">
   <h2 class="checkout-title">Finalizar pedido</h2>
   <p class="checkout-subtitle">Confira seu produto e informe o e-mail para contato e entrega.</p>
   <div class="cart-product">
    <img class="cart-product-img" id="cartProductImg" alt="" hidden>
    <div class="cart-product-info"><div class="cart-product-name" id="cartProductName">—</div><div class="cart-product-meta">1 item • Produto digital</div><div class="cart-product-price" id="cartProductPrice">—</div></div>
   </div>
   <div class="payment-method"><div class="payment-method-icon">PIX</div><div class="payment-method-text"><strong>Pagamento via Pix</strong><span>Confira os dados antes de pagar</span></div></div>
   <div class="field-group"><label class="field-label" for="customerEmail">E-mail para entrega</label><input class="email-input" id="customerEmail" type="email" autocomplete="email" placeholder="seuemail@exemplo.com"></div>
   <div class="field-group"><label class="field-label" for="confirmEmail">Confirme seu e-mail</label><input class="email-input" id="confirmEmail" type="email" autocomplete="email" placeholder="Digite o e-mail novamente"></div>
   <div class="form-error" id="formError" role="alert"></div>
   <button class="primary-btn" type="button" id="btnGenerate" onclick="generatePayment()">Continuar para pagamento</button>
  </div>
  <div class="checkout-screen" id="screenPayment">
   <div class="payment-content">
    <h2 class="checkout-title">Pague com Pix</h2>
    <p class="checkout-subtitle">Escaneie o QR Code ou copie o código para pagar no aplicativo do seu banco.</p>
    <div class="pix-timer" id="pixTimer">24:00:00</div>
    <div class="qr-box"><div id="pixQr"></div></div>
    <label class="field-label" for="pixPayload">Pix Copia e Cola</label>
    <div class="pix-copy-row"><textarea class="pix-code" id="pixPayload" readonly rows="3"></textarea><button class="copy-btn" type="button" onclick="copyPix()">Copiar código Pix</button></div>
    <div class="copy-feedback" id="copyFeedback" aria-live="polite"></div>
    <div class="order-resume">
     <div class="order-resume-row"><span class="order-resume-label">Produto</span><span class="order-resume-value" id="resumeProductName">—</span></div>
     <div class="order-resume-row"><span class="order-resume-label">E-mail</span><span class="order-resume-value" id="resumeEmail">—</span></div>
     <div class="order-resume-row"><span class="order-resume-label">Pagamento</span><span class="order-resume-value">Pix</span></div>
     <div class="order-resume-total"><span>Total do pedido</span><strong id="resumeTotal">—</strong></div>
    </div>
    <div class="how-to-pay"><h4>Como pagar</h4><ol><li>Copie o código Pix ou escaneie o QR Code.</li><li>Abra o aplicativo do seu banco e confira o recebedor e o valor.</li><li>Confirme o pagamento somente se os dados estiverem corretos.</li><li>Guarde o comprovante até receber seu produto.</li></ol></div>
   </div>
   <div class="payment-sticky">
    <div class="sticky-total"><span>Total a pagar</span><strong id="stickyTotal">—</strong></div>
    <button class="primary-btn" type="button" id="btnPaid" onclick="markAsPaid()">Já realizei o pagamento</button>
    <div class="waiting-note" id="waitingNote" hidden>Este site ainda não está conectado a uma confirmação automática. O botão não confirma o recebimento do dinheiro. Aguarde a conferência do pagamento pelo vendedor.</div>
    <button class="secondary-btn" type="button" onclick="backToCart()">Voltar ao pedido</button>
   </div>
  </div>
 </section>
</div>

<script>
const SUPABASE_URL = 'https://uvmlovadmbyiuvjogepv.supabase.co';
const SUPABASE_KEY = 'sb_publishable_4eUg8dwrnmVZCcCQiEANvA_DgXwvOST';
const PIX_KEY = '28bc4051-cfa1-4c65-b083-4f5baf8c62d1';
const PIX_RECEIVER_NAME = 'Gabriel Augusto';
const PIX_RECEIVER_CITY = 'Santa Luzia';

const supabaseClient = window.supabase.createClient(SUPABASE_URL, SUPABASE_KEY);
let selectedProduct = null;
let currentPixPayload = '';
let timerInterval = null;
let waitingTimeout = null;

function escapeHTML(value){
 return String(value ?? '').replace(/[&<>"']/g, c => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
}
function formatPrice(value){
 const n = Number(value);
 return Number.isFinite(n) ? n.toLocaleString('pt-BR',{style:'currency',currency:'BRL'}) : 'Consulte';
}
function productPrice(product){
 const base = Number(product.price);
 const promo = product.promo_price == null ? null : Number(product.promo_price);
 return Number.isFinite(promo) && promo > 0 && Number.isFinite(base) && promo < base ? promo : base;
}
function searchNotice(){alert('A pesquisa será disponibilizada em breve.');}
function cartNotice(){alert('Para comprar, escolha um produto e toque em “Comprar agora”.');}

function openCheckout(product){
 const amount = productPrice(product);
 if(!Number.isFinite(amount) || amount <= 0){alert('Este produto está sem um preço válido. Avise o responsável pela loja.');return;}
 selectedProduct = {name:String(product.name || 'Produto digital'),amount,image:product.image_url || ''};
 document.getElementById('cartProductName').textContent = selectedProduct.name;
 document.getElementById('cartProductPrice').textContent = formatPrice(amount);
 const img = document.getElementById('cartProductImg');
 if(selectedProduct.image){img.src=selectedProduct.image;img.alt=selectedProduct.name;img.hidden=false;}else{img.hidden=true;img.removeAttribute('src');}
 document.getElementById('customerEmail').value='';
 document.getElementById('confirmEmail').value='';
 document.getElementById('formError').textContent='';
 document.getElementById('waitingNote').hidden=true;
 document.getElementById('btnPaid').disabled=false;
 document.getElementById('btnPaid').textContent='Já realizei o pagamento';
 showScreen('cart');updateProgress(1);
 document.getElementById('checkoutModal').classList.add('visible');
 document.body.classList.add('modal-open');
}
function closeCheckout(){
 document.getElementById('checkoutModal').classList.remove('visible');
 document.body.classList.remove('modal-open');
 clearInterval(timerInterval);
 clearTimeout(waitingTimeout);
}
function backdropClose(event){if(event.target.id==='checkoutModal')closeCheckout();}
function showScreen(name){
 document.getElementById('screenCart').classList.toggle('active',name==='cart');
 document.getElementById('screenPayment').classList.toggle('active',name==='payment');
}
function updateProgress(step){
 const fill=document.getElementById('progressFill');
 [1,2,3].forEach(n=>{
  const el=document.getElementById('step'+n);
  el.className='progress-step'+(n<step?' done':n===step?' active':'');
  el.querySelector('.progress-dot').textContent=n<step?'✓':String(n);
 });
 fill.style.width=step===1?'0%':step===2?'50%':'100%';
}
function backToCart(){clearInterval(timerInterval);clearTimeout(waitingTimeout);showScreen('cart');updateProgress(1);}

function tlv(id,value){
 const s=String(value),len=new TextEncoder().encode(s).length;
 if(len>99)throw new Error('Campo Pix muito longo.');
 return id+String(len).padStart(2,'0')+s;
}
function crc16(payload){
 let crc=0xFFFF;
 for(let i=0;i<payload.length;i++){crc^=payload.charCodeAt(i)<<8;for(let j=0;j<8;j++)crc=(crc&0x8000)?((crc<<1)^0x1021):(crc<<1);crc&=0xFFFF;}
 return crc.toString(16).toUpperCase().padStart(4,'0');
}
function cleanPixText(value,max){
 return String(value).normalize('NFD').replace(/[\u0300-\u036f]/g,'').replace(/[^A-Za-z0-9 ]/g,'').trim().replace(/\s+/g,' ').toUpperCase().slice(0,max);
}
function buildPixPayload(amount){
 const merchant=tlv('00','br.gov.bcb.pix')+tlv('01',PIX_KEY);
 const additional=tlv('05','***');
 let p=tlv('00','01')+tlv('01','11')+tlv('26',merchant)+tlv('52','0000')+tlv('53','986')+tlv('54',amount.toFixed(2))+tlv('58','BR')+tlv('59',cleanPixText(PIX_RECEIVER_NAME,25))+tlv('60',cleanPixText(PIX_RECEIVER_CITY,15))+tlv('62',additional)+'6304';
 return p+crc16(p);
}
function startTimer(){
 let total=24*60*60;
 const el=document.getElementById('pixTimer');
 clearInterval(timerInterval);
 function tick(){
  el.textContent=[Math.floor(total/3600),Math.floor((total%3600)/60),total%60].map(v=>String(v).padStart(2,'0')).join(':');
  if(total<=0){clearInterval(timerInterval);return;}total--;
 }
 tick();timerInterval=setInterval(tick,1000);
}
function generatePayment(){
 if(!selectedProduct)return;
 const email=document.getElementById('customerEmail').value.trim();
 const confirm=document.getElementById('confirmEmail').value.trim();
 const error=document.getElementById('formError');error.textContent='';
 if(!email||!confirm){error.textContent='Preencha os dois campos de e-mail.';return;}
 if(!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)){error.textContent='Digite um e-mail válido.';return;}
 if(email.toLowerCase()!==confirm.toLowerCase()){error.textContent='Os e-mails não são iguais. Confira e tente novamente.';return;}
 try{
  currentPixPayload=buildPixPayload(selectedProduct.amount);
  document.getElementById('resumeProductName').textContent=selectedProduct.name;
  document.getElementById('resumeEmail').textContent=email;
  document.getElementById('resumeTotal').textContent=formatPrice(selectedProduct.amount);
  document.getElementById('stickyTotal').textContent=formatPrice(selectedProduct.amount);
  document.getElementById('pixPayload').value=currentPixPayload;
  document.getElementById('copyFeedback').textContent='';
  document.getElementById('waitingNote').hidden=true;
  document.getElementById('btnPaid').disabled=false;
  document.getElementById('btnPaid').textContent='Já realizei o pagamento';
  const qr=document.getElementById('pixQr');qr.innerHTML='';
  if(window.QRCode){
   new QRCode(qr,{text:currentPixPayload,width:200,height:200,colorDark:'#000000',colorLight:'#ffffff',correctLevel:QRCode.CorrectLevel.M});
  }else{qr.textContent='Use o código Pix Copia e Cola abaixo.';qr.style.color='#111';}
  showScreen('payment');updateProgress(2);startTimer();
  document.querySelector('.payment-content').scrollTop=0;
 }catch(err){console.error(err);error.textContent='Não foi possível montar o Pix. Confira a chave e os dados do recebedor.';}
}
async function copyPix(){
 const feedback=document.getElementById('copyFeedback');
 if(!currentPixPayload){feedback.textContent='Gere o Pix novamente.';return;}
 try{await navigator.clipboard.writeText(currentPixPayload);feedback.textContent='Código Pix copiado.';}
 catch(err){
  const field=document.getElementById('pixPayload');field.focus();field.select();
  feedback.textContent=document.execCommand('copy')?'Código Pix copiado.':'Selecione e copie o código manualmente.';
 }
}
function markAsPaid(){
 const button=document.getElementById('btnPaid');
 document.getElementById('waitingNote').hidden=false;
 button.textContent='Aguarde 5s';
 button.disabled=true;
 clearTimeout(waitingTimeout);
 waitingTimeout=setTimeout(()=>{
  button.textContent='Aguardando confirmação';
 },5000);
}

function renderProduct(product,index){
 const price=Number(product.price);
 const promo=product.promo_price==null?null:Number(product.promo_price);
 const hasPromo=Number.isFinite(promo)&&promo>0&&Number.isFinite(price)&&promo<price;
 const name=escapeHTML(product.name);
 const image=product.image_url?`
  <div class="image-wrap">
   <img class="product-image" src="${escapeHTML(product.image_url)}" alt="${name}" loading="lazy" onerror="this.hidden=true;this.nextElementSibling.hidden=false">
   <div class="image-placeholder" hidden><span class="placeholder-symbol">⚡</span><strong>${name}</strong><small>FREEARD OFC</small></div>
  </div>`:`
  <div class="image-wrap"><div class="image-placeholder"><span class="placeholder-symbol">⚡</span><strong>${name}</strong><small>FREEARD OFC</small></div></div>`;
 const priceMarkup=hasPromo?`
  <div class="price-line"><span class="old">${formatPrice(price)}</span></div>
  <div class="offer-line"><span class="discount">-${Math.round((1-promo/price)*100)}%</span><span class="price">${formatPrice(promo)}</span></div>`:`
  <div class="price-line"><span class="price">${formatPrice(price)}</span></div>`;
 return `<article class="card">${image}<div class="info">
  <div class="name">${name}</div>${priceMarkup}
  <div class="pix">À vista no Pix</div>
  <div class="buttons"><button class="buy" type="button" data-product-index="${index}">
   <svg viewBox="0 0 24 24" aria-hidden="true"><circle cx="9" cy="20" r="1.4"/><circle cx="18" cy="20" r="1.4"/><path d="M2.5 3h2l2.2 12.1a2 2 0 0 0 2 1.6h9.1a2 2 0 0 0 1.9-1.5L21 8H6"/></svg>
   Comprar agora
  </button></div>
 </div></article>`;
}
async function loadProducts(){
 const container=document.getElementById('products');
 try{
  const {data,error}=await supabaseClient.from('products').select('id,name,description,price,image_url,promo_price,published,created_at').eq('published',true).order('created_at',{ascending:true});
  if(error){console.error('Erro ao carregar produtos:',error);container.innerHTML='<div class="status-message">Não foi possível carregar os produtos. Verifique as permissões da tabela no Supabase.</div>';return;}
  if(!data||data.length===0){container.innerHTML='<div class="status-message">Nenhum produto publicado foi encontrado.</div>';return;}
  container.innerHTML=data.map((p,i)=>renderProduct(p,i)).join('');
  container.querySelectorAll('[data-product-index]').forEach(button=>button.addEventListener('click',()=>{
   const product=data[Number(button.dataset.productIndex)];if(product)openCheckout(product);
  }));
 }catch(err){console.error('Falha ao buscar produtos:',err);container.innerHTML='<div class="status-message">Ocorreu um erro ao carregar a loja. Tente novamente mais tarde.</div>';}
}
loadProducts();
</script>
</body>
</html>
