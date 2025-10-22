function ProductsView({ products, setProducts, query }) {
  const [editing, setEditing] = useState(null);
  const [form, setForm] = useState({ name: "", price: 0, stock: 0, size: "M" });

  useEffect(() => {
    if (editing) setForm(editing);
    else setForm({ name: "", price: 0, stock: 0, size: "M" });
  }, [editing]);

  const save = () => {
    if (!form.name) return alert("Nama produk harus diisi");
    if (editing) {
      setProducts(prev => prev.map(p => (p.id === editing.id ? { ...form } : p)));
      setEditing(null);
    } else {
      const item = { id: uid(), ...form };
      setProducts(prev => [item, ...prev]);
    }
  };

  const del = (id) => {
    if (!confirm("Hapus produk ini?")) return;
    setProducts(prev => prev.filter(p => p.id !== id));
  };

  const updateStock = (id, stock) => {
    setProducts(prev =>
      prev.map(p => (p.id === id ? { ...p, stock: Number(stock) } : p))
    );
  };

  const filtered = products.filter(p =>
    !query || p.name.toLowerCase().includes(query.toLowerCase())
  );

  return (
    <div className="space-y-4">
      <div className="bg-white p-4 rounded border">
        <h3 className="font-medium">Tambah Produk</h3>
        <div className="mt-3 grid grid-cols-1 md:grid-cols-4 gap-3">
          <input
            value={form.name}
            onChange={(e) => setForm(f => ({ ...f, name: e.target.value }))}
            placeholder="Nama produk"
            className="border rounded px-2 py-1"
          />
          <input
            type="number"
            value={form.price}
            onChange={(e) => setForm(f => ({ ...f, price: Number(e.target.value) }))}
            placeholder="Harga (Rp)"
            className="border rounded px-2 py-1"
          />
          <select
            value={form.size}
            onChange={(e) => setForm(f => ({ ...f, size: e.target.value }))}
            className="border rounded px-2 py-1"
          >
            {["S", "M", "L", "XL", "XXL"].map(s => (
              <option key={s}>{s}</option>
            ))}
          </select>
          <input
            type="number"
            value={form.stock}
            onChange={(e) => setForm(f => ({ ...f, stock: Number(e.target.value) }))}
            placeholder="Stok"
            className="border rounded px-2 py-1"
          />
        </div>
        <div className="mt-3 flex gap-2">
          <button onClick={save} className="bg-green-600 text-white px-3 py-1 rounded">
            Simpan
          </button>
          {editing && (
            <button onClick={() => setEditing(null)} className="px-3 py-1 border rounded">
              Batal
            </button>
          )}
        </div>
      </div>

      <div className="bg-white p-4 rounded border">
        <h4 className="font-medium">Daftar Produk ({filtered.length})</h4>
        <div className="mt-3 space-y-2">
          {filtered.map(p => (
            <div key={p.id} className="flex items-center justify-between border rounded p-2">
              <div>
                <div className="font-medium">{p.name}</div>
                <div className="text-sm text-gray-500">
                  Rp {Number(p.price).toLocaleString("id-ID")} — Ukuran: {p.size}
                </div>
              </div>
              <div className="flex items-center gap-3">
                <input
                  type="number"
                  value={p.stock}
                  onChange={(e) => updateStock(p.id, e.target.value)}
                  className="w-16 border rounded px-2 py-1 text-sm"
                />
                <button
                  onClick={() => setEditing(p)}
                  className="px-2 py-1 border rounded text-sm"
                >
                  Edit
                </button>
                <button
                  onClick={() => del(p.id)}
                  className="px-2 py-1 border rounded text-sm"
                >
                  Hapus
                </button>
              </div>
            </div>
          ))}
          {filtered.length === 0 && (
            <div className="text-sm text-gray-500">Tidak ada produk.</div>
          )}
        </div>
      </div>
    </div>
  );
}
