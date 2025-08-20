# love-bite
Hi how are you
import React, { useEffect, useMemo, useState } from "react"; import { motion } from "framer-motion"; import { Plus, ShoppingCart, Trash2, Wallet, QrCode, Copy, Link as LinkIcon, Download, History, FileText } from "lucide-react"; import QRCode from "qrcode"; import { jsPDF } from "jspdf";

// ---------- Helper utils ---------- const money = (n) => (Number(n || 0)).toFixed(2); const uid = () => Math.random().toString(36).slice(2, 9).toUpperCase(); const now = () => new Date().toISOString();

const save = (k, v) => localStorage.setItem(k, JSON.stringify(v)); const load = (k, d) => { try { return JSON.parse(localStorage.getItem(k)) ?? d; } catch { return d; } };

// ---------- BRAND ---------- const BRAND = { name: "LOVE BITE", tagline: "Handmade Goodness", primary: "bg-red-700", primaryText: "text-red-700", };

// ---------- Root App ---------- export default function App() { const [products, setProducts] = useState(() => load("lb_products", [])); const [cart, setCart] = useState(() => load("lb_cart", {})); const [upi, setUpi] = useState(() => load("lb_upi", { pa: "", pn: "Love Bite", tn: "Love Bite Order" })); const [orders, setOrders] = useState(() => load("lb_orders", [])); const [showCheckout, setShowCheckout] = useState(false);

useEffect(() => save("lb_products", products), [products]); useEffect(() => save("lb_cart", cart), [cart]); useEffect(() => save("lb_upi", upi), [upi]); useEffect(() => save("lb_orders", orders), [orders]);

const addProduct = (p) => setProducts((prev) => [...prev, { ...p, id: uid() }]); const removeProduct = (id) => setProducts((prev) => prev.filter((p) => p.id !== id));

const addToCart = (p) => setCart((prev) => ({ ...prev, [p.id]: (prev[p.id] || 0) + 1 })); const decFromCart = (id) => setCart((prev) => { const q = Math.max(0, (prev[id] || 0) - 1); const next = { ...prev }; if (q === 0) delete next[id]; else next[id] = q; return next; }); const clearCart = () => setCart({});

const items = useMemo(() => products.filter(p => cart[p.id]).map(p => ({ ...p, qty: cart[p.id] })), [products, cart]); const subtotal = useMemo(() => items.reduce((s, i) => s + i.price * i.qty, 0), [items]);

const recordOrder = () => { const id = LB-${uid()}; const order = { id, ts: now(), items, amount: subtotal }; setOrders((o) => [order, ...o]); return order; };

const onPaid = () => { const order = recordOrder(); clearCart(); setShowCheckout(false); // Auto-download invoice downloadInvoice(order, upi); };

return ( <div className="min-h-screen bg-neutral-50 text-neutral-900"> <header className="sticky top-0 z-20 bg-white/90 backdrop-blur border-b"> <div className="max-w-6xl mx-auto px-4 py-3 flex items-center justify-between"> <BrandMark /> <div className="flex items-center gap-2"> <a href="#history" className="px-3 py-2 rounded-2xl border inline-flex items-center gap-2 text-sm"><History className="h-4 w-4"/>Orders</a> <button onClick={() => setShowCheckout((v) => !v)} className={inline-flex items-center gap-2 px-4 py-2 rounded-2xl shadow text-white ${BRAND.primary}}> <ShoppingCart className="h-5 w-5" /> Cart · ₹{money(subtotal)} </button> </div> </div> </header>

<main className="max-w-6xl mx-auto p-4 grid lg:grid-cols-3 gap-6">
    <section className="lg:col-span-2 space-y-6">
      <Hero />
      <ProductForm onAdd={addProduct} />
      <ProductGrid products={products} onAdd={addToCart} onDelete={removeProduct} />
    </section>

    <aside className="lg:col-span-1">
      <CartPanel
        items={items}
        subtotal={subtotal}
        onInc={(id)=>addToCart(products.find(p=>p.id===id))}
        onDec={decFromCart}
        onClear={clearCart}
        onCheckout={() => setShowCheckout(true)}
      />

      <Checkout
        open={showCheckout}
        onClose={() => setShowCheckout(false)}
        upi={upi}
        setUpi={setUpi}
        amount={subtotal}
        orderItems={items}
        onPaid={onPaid}
      />
    </aside>

    <section id="history" className="lg:col-span-3">
      <OrderHistory orders={orders} onDownload={(o)=>downloadInvoice(o, upi)} />
    </section>
  </main>

  <footer className="max-w-6xl mx-auto p-6 text-sm text-neutral-500">
    <p>
      Payment direct bank me aayega: apna UPI ID (jaise <code>yourname@okhdfcbank</code>) Checkout me save karein. QR/Link se customer pay karega.
    </p>
  </footer>
</div>

); }

// ---------- Components ---------- function BrandMark() { return ( <div className="flex items-center gap-3"> <div className="h-10 w-10 rounded-full grid place-items-center text-white font-black shadow-inner" style={{ background: "#8B0000" }}> LB </div> <div> <div className="text-xl font-extrabold tracking-wide">LOVE BITE</div> <div className="text-xs text-neutral-500 -mt-1">Handmade Goodness</div> </div> </div> ); }

function Hero() { return ( <div className="rounded-3xl p-6 bg-gradient-to-r from-red-700 to-rose-600 text-white shadow"> <div className="flex flex-col md:flex-row md:items-center md:justify-between gap-4"> <div> <div className="text-2xl font-bold">Welcome to LOVE BITE</div> <p className="text-sm text-white/90">Add your products, share UPI QR, aur bechna shuru karein – bina gateway fees!</p> </div> <div className="text-white/90 text-sm">Tagline: <em>Handmade Goodness</em></div> </div> </div> ); }

function ProductForm({ onAdd }) { const [name, setName] = useState(""); const [price, setPrice] = useState(""); const [img, setImg] = useState("");

const submit = (e) => { e.preventDefault(); if (!name || !price) return; onAdd({ name, price: Number(price), image: img }); setName(""); setPrice(""); setImg(""); };

return ( <motion.form onSubmit={submit} layout className="p-4 rounded-3xl bg-white shadow"> <h2 className="font-semibold mb-3 flex items-center gap-2"><Plus className="h-5 w-5"/>Add Product</h2> <div className="grid md:grid-cols-4 gap-3"> <input value={name} onChange={(e)=>setName(e.target.value)} placeholder="Name" className="px-3 py-2 rounded-xl border" /> <input value={price} onChange={(e)=>setPrice(e.target.value)} placeholder="Price (₹)" type="number" step="0.01" className="px-3 py-2 rounded-xl border" /> <input value={img} onChange={(e)=>setImg(e.target.value)} placeholder="Image URL (optional)" className="px-3 py-2 rounded-xl border" /> <button className={px-4 py-2 rounded-2xl text-white shadow ${BRAND.primary}}>Add</button> </div> </motion.form> ); }

function ProductGrid({ products, onAdd, onDelete }) { if (!products.length) { return ( <div className="p-6 rounded-3xl bg-white shadow text-neutral-600"> Abhi koi product nahi hai. Upar wale form se product add karein. </div> ); }

return ( <div className="grid sm:grid-cols-2 lg:grid-cols-3 gap-4"> {products.map((p) => ( <motion.div key={p.id} layout className="rounded-3xl bg-white shadow overflow-hidden flex flex-col"> {p.image ? ( <img src={p.image} alt={p.name} className="h-40 w-full object-cover"/> ) : ( <div className="h-40 w-full bg-neutral-100 grid place-items-center text-neutral-400">No Image</div> )} <div className="p-4 flex-1 flex flex-col gap-2"> <div className="font-semibold">{p.name}</div> <div className="text-sm text-neutral-600">₹{money(p.price)}</div> <div className="mt-auto flex gap-2"> <button onClick={() => onAdd(p)} className={flex-1 px-3 py-2 rounded-xl text-white shadow ${BRAND.primary}}>Add to cart</button> <button onClick={() => onDelete(p.id)} className="px-3 py-2 rounded-xl border text-red-600"><Trash2 className="h-4 w-4"/></button> </div> </div> </motion.div> ))} </div> ); }

function CartPanel({ items, subtotal, onInc, onDec, onClear, onCheckout }) { return ( <div className="sticky top-24 space-y-3"> <div className="p-4 rounded-3xl bg-white shadow"> <h3 className="font-semibold mb-3 flex items-center gap-2"><ShoppingCart className="h-5 w-5"/>Cart</h3> {!items.length ? ( <p className="text-sm text-neutral-500">Cart khali hai.</p> ) : ( <div className="space-y-2"> {items.map(i => ( <div key={i.id} className="flex items-center justify-between gap-2"> <div className="text-sm flex-1">{i.name}</div> <div className="text-xs">₹{money(i.price)}</div> <div className="flex items-center gap-1"> <button onClick={()=>onDec(i.id)} className="px-2 rounded-lg border">-</button> <span className="text-sm w-6 text-center">{i.qty}</span> <button onClick={()=>onInc(i.id)} className="px-2 rounded-lg border">+</button> </div> </div> ))} <div className="pt-2 mt-2 border-t flex items-center justify-between"> <span className="font-semibold">Total</span> <span className="font-semibold">₹{money(subtotal)}</span> </div> <div className="flex gap-2 pt-2"> <button onClick={onCheckout} className={flex-1 px-4 py-2 rounded-2xl text-white shadow inline-flex items-center justify-center gap-2 ${BRAND.primary}}> <Wallet className="h-4 w-4"/> Checkout </button> <button onClick={onClear} className="px-4 py-2 rounded-2xl border">Clear</button> </div> </div> )} </div> </div> ); }

function Checkout({ open, onClose, upi, setUpi, amount, orderItems, onPaid }) { const [qr, setQr] = useState(""); const [copied, setCopied] = useState(false); const upiUrl = useMemo(() => { const am = Number(amount || 0).toFixed(2); const tn = encodeURIComponent(upi.tn || "Love Bite Order"); const pn = encodeURIComponent(upi.pn || "Love Bite"); const pa = encodeURIComponent(upi.pa || ""); if (!upi.pa || amount <= 0) return ""; return upi://pay?pa=${pa}&pn=${pn}&am=${am}&cu=INR&tn=${tn}; }, [upi, amount]);

useEffect(() => { if (!upiUrl) { setQr(""); return; } QRCode.toDataURL(upiUrl, { margin: 1, width: 320 }) .then(setQr) .catch(() => setQr("")); }, [upiUrl]);

const copy = async () => { try { await navigator.clipboard.writeText(upiUrl); setCopied(true); setTimeout(()=>setCopied(false), 1200);} catch {} };

if (!open) return null;

return ( <div className="fixed inset-0 z-40 bg-black/40 grid place-items-center p-4" onClick={onClose}> <motion.div onClick={(e)=>e.stopPropagation()} initial={{scale:0.95, opacity:0}} animate={{scale:1, opacity:1}} className="w-full max-w-md rounded-3xl bg-white shadow-xl overflow-hidden"> <div className={p-5 border-b flex items-center justify-between ${BRAND.primary} text-white}> <h3 className="font-semibold text-lg flex items-center gap-2"><QrCode className="h-5 w-5"/> UPI Checkout</h3> <button onClick={onClose} className="px-3 py-1 rounded-xl bg-white/20">Close</button> </div> <div className="p-5 space-y-4"> <div className="grid gap-3"> <label className="text-sm">UPI ID (pa)</label> <input value={upi.pa} onChange={(e)=>setUpi({...upi, pa:e.target.value})} placeholder="yourname@okhdfcbank" className="px-3 py-2 rounded-xl border"/> <label className="text-sm">Payee Name (pn)</label> <input value={upi.pn} onChange={(e)=>setUpi({...upi, pn:e.target.value})} placeholder="Love Bite" className="px-3 py-2 rounded-xl border"/> <label className="text-sm">Note (tn)</label> <input value={upi.tn} onChange={(e)=>setUpi({...upi, tn:e.target.value})} placeholder="Love Bite Order" className="px-3 py-2 rounded-xl border"/> </div>

<OrderSummary items={orderItems} total={amount} />

      {upiUrl ? (
        <div className="grid place-items-center gap-3">
          {qr && <img src={qr} alt="UPI QR" className="w-56 h-56"/>}
          <a href={upiUrl} className={`px-4 py-2 rounded-2xl text-white shadow inline-flex items-center gap-2 ${BRAND.primary}`}><LinkIcon className="h-4 w-4"/>Pay using UPI app</a>
          <button onClick={copy} className="px-3 py-2 rounded-2xl border inline-flex items-center gap-2"><Copy className="h-4 w-4"/>{copied?"Copied":"Copy payment link"}</button>
          <p className="text-xs text-neutral-500">Scan QR ya button dabakar Google Pay / PhonePe / Paytm se payment bhejein.</p>
          <button onClick={onPaid} className="mt-1 px-4 py-2 rounded-2xl bg-emerald-600 text-white inline-flex items-center gap-2"><Download className="h-4 w-4"/>Payment received & Download Invoice</button>
        </div>
      ) : (
        <p className="text-sm text-red-600">UPI ID bharein aur cart me items add karein.</p>
      )}
    </div>
  </motion.div>
</div>

); }

function OrderSummary({ items, total }) { return ( <div className="rounded-2xl bg-neutral-50 border p-3"> <div className="text-sm font-semibold mb-2">Order Summary</div> {!items.length ? ( <div className="text-sm text-neutral-500">Cart khali hai.</div> ) : ( <div className="space-y-1"> {items.map(i => ( <div key={i.id} className="text-sm flex items-center justify-between"> <span>{i.name} × {i.qty}</span> <span>₹{money(i.price * i.qty)}</span> </div> ))} <div className="pt-2 mt-2 border-t flex items-center justify-between font-semibold"> <span>Total</span> <span>₹{money(total)}</span> </div> </div> )} </div> ); }

function OrderHistory({ orders, onDownload }) { return ( <div className="p-4 rounded-3xl bg-white shadow mt-6"> <h3 className="font-semibold mb-3 flex items-center gap-2"><FileText className="h-5 w-5"/>Order History</h3> {!orders.length ? ( <p className="text-sm text-neutral-500">Abhi koi order nahi hai.</p> ) : ( <div className="space-y-2"> {orders.map((o) => ( <div key={o.id} className="flex items-center justify-between text-sm"> <div className="flex-1"> <div className="font-medium">{o.id}</div> <div className="text-neutral-500">{new Date(o.ts).toLocaleString()}</div> </div> <div className="w-24 text-right font-semibold">₹{money(o.amount)}</div> <button onClick={()=>onDownload(o)} className="ml-3 px-3 py-2 rounded-xl border inline-flex items-center gap-2"><Download className="h-4 w-4"/>Invoice</button> </div> ))} </div> )} </div> ); }

// ---------- Invoice ---------- function downloadInvoice(order, upi) { try { const doc = new jsPDF(); const left = 14; let y = 16; doc.setFontSize(18); doc.text("LOVE BITE", left, y); y += 6; doc.setFontSize(11); doc.text("Handmade Goodness", left, y); y += 10;

doc.setFontSize(12);
doc.text(`Invoice: ${order.id}`, left, y); y += 6;
doc.text(`Date: ${new Date(order.ts).toLocaleString()}`, left, y); y += 8;

doc.text(`Payee: ${upi.pn || "Love Bite"}`, left, y); y += 6;
doc.text(`UPI: ${upi.pa || ""}`, left, y); y += 8;

doc.setFontSize(12);
doc.text("Items:", left, y); y += 6;
order.items.forEach((i) => {
  doc.text(`${i.name} x ${i.qty}`, left, y);
  doc.text(`₹${money(i.price * i.qty)}`, 180, y, { align: "right" });
  y += 6;
});
y += 2;
doc.line(left, y, 196 - left, y); y += 6;
doc.setFontSize(13);
doc.text("Total", left, y);
doc.text(`₹${money(order.amount)}`, 180, y, { align: "right" });

y += 16;
doc.setFontSize(10);
doc.text("Thank you for shopping with LOVE BITE!", left, y);

doc.save(`${order.id}.pdf`);

} catch (e) { alert("Invoice generate nahi hua. Try again."); } }

