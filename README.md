# madridbet-Wolf
import Link from "next/link";

const Stat = ({ label, value }: { label: string; value: string }) => (
  <div className="rounded-2xl border border-white/10 bg-white/5 p-4">
    <div className="text-sm text-white/70">{label}</div>
    <div className="mt-1 text-2xl font-semibold text-white">{value}</div>
  </div>
);

const Pill = ({ children }: { children: React.ReactNode }) => (
  <span className="inline-flex items-center rounded-full border border-white/10 bg-white/5 px-3 py-1 text-sm text-white/80">
    {children}
  </span>
);

const Card = ({
  title,
  desc,
  href,
}: {
  title: string;
  desc: string;
  href: string;
}) => (
  <Link
    href={href}
    className="group rounded-3xl border border-white/10 bg-white/5 p-6 transition hover:bg-white/10"
  >
    <div className="text-lg font-semibold text-white">{title}</div>
    <div className="mt-2 text-sm text-white/70">{desc}</div>
    <div className="mt-4 text-sm text-white/80 group-hover:text-white">
      Keşfet →
    </div>
  </Link>
);

export default function Home() {
  return (
    <div className="min-h-screen bg-[#070A12] text-white">
      {/* Top bar */}
      <header className="sticky top-0 z-50 border-b border-white/10 bg-[#070A12]/80 backdrop-blur">
        <div className="mx-auto flex max-w-6xl items-center gap-3 px-4 py-3">
          <div className="flex items-center gap-2">
            <div className="h-9 w-9 rounded-2xl bg-white/10" />
            <div className="leading-tight">
              <div className="text-sm font-semibold">MadridBet</div>
              <div className="text-xs text-white/60">Modern Bahis Deneyimi</div>
            </div>
          </div>

          <div className="ml-auto hidden w-[420px] items-center gap-2 rounded-2xl border border-white/10 bg-white/5 px-3 py-2 md:flex">
            <div className="h-2 w-2 rounded-full bg-white/40" />
            <input
              className="w-full bg-transparent text-sm outline-none placeholder:text-white/40"
              placeholder="Oyun, takım, lig, turnuva ara…"
            />
          </div>

          <div className="ml-auto flex items-center gap-2 md:ml-0">
            <Link
              href="/auth/login"
              className="rounded-2xl border border-white/10 bg-white/5 px-4 py-2 text-sm hover:bg-white/10"
            >
              Giriş
            </Link>
            <Link
              href="/auth/register"
              className="rounded-2xl bg-white px-4 py-2 text-sm font-semibold text-black hover:opacity-90"
            >
              Kayıt Ol
            </Link>
          </div>
        </div>

        {/* Nav */}
        <nav className="mx-auto max-w-6xl px-4 pb-3">
          <div className="flex flex-wrap gap-2">
            <Pill>Canlı</Pill>
            <Link href="/sports" className="hover:opacity-90">
              <Pill>Spor</Pill>
            </Link>
            <Link href="/casino" className="hover:opacity-90">
              <Pill>Casino</Pill>
            </Link>
            <Link href="/live-casino" className="hover:opacity-90">
              <Pill>Canlı Casino</Pill>
            </Link>
            <Link href="/promotions" className="hover:opacity-90">
              <Pill>Promosyonlar</Pill>
            </Link>
            <Link href="/vip" className="hover:opacity-90">
              <Pill>VIP</Pill>
            </Link>
            <Link href="/help" className="hover:opacity-90">
              <Pill>Yardım</Pill>
            </Link>
          </div>
        </nav>
      </header>

      {/* Hero */}
      <main className="mx-auto max-w-6xl px-4">
        <section className="grid gap-8 py-10 md:grid-cols-2 md:items-center">
          <div>
            <div className="inline-flex items-center gap-2 rounded-full border border-white/10 bg-white/5 px-3 py-1 text-xs text-white/80">
              <span className="h-2 w-2 rounded-full bg-white/60" />
              Hızlı • Temiz • Mobil uyumlu
            </div>

            <h1 className="mt-4 text-4xl font-semibold leading-tight md:text-5xl">
              Daha net. Daha hızlı.
              <span className="block text-white/70">
                Bahis & casino deneyimi.
              </span>
            </h1>

            <p className="mt-4 text-white/70">
              Ana kategoriler, hızlı arama ve sade promosyon akışı ile “kalabalık
              site” hissini bitiren yeni arayüz.
            </p>

            <div className="mt-6 flex gap-3">
              <Link
                href="/auth/register"
                className="rounded-2xl bg-white px-5 py-3 text-sm font-semibold text-black hover:opacity-90"
              >
                Hemen Başla
              </Link>
              <Link
                href="/promotions"
                className="rounded-2xl border border-white/10 bg-white/5 px-5 py-3 text-sm hover:bg-white/10"
              >
                Promosyonlara Bak
              </Link>
            </div>

            <div className="mt-8 grid grid-cols-3 gap-3">
              <Stat label="Aktif Turnuva" value="6" />
              <Stat label="Jackpot" value="₺ 815M+" />
              <Stat label="Canlı Maç" value="120+" />
            </div>
          </div>

          <div className="rounded-3xl border border-white/10 bg-gradient-to-b from-white/10 to-white/5 p-6">
            <div className="text-sm text-white/70">Bugün Öne Çıkanlar</div>
            <div className="mt-4 grid gap-3">
              <div className="rounded-2xl border border-white/10 bg-black/20 p-4">
                <div className="text-sm font-semibold">Canlı Maçlar</div>
                <div className="mt-1 text-sm text-white/70">
                  En çok oynanan 10 karşılaşma + hızlı kupon.
                </div>
              </div>
              <div className="rounded-2xl border border-white/10 bg-black/20 p-4">
                <div className="text-sm font-semibold">Popüler Slotlar</div>
                <div className="mt-1 text-sm text-white/70">
                  Haftanın trend slotları, tek ekranda.
                </div>
              </div>
              <div className="rounded-2xl border border-white/10 bg-black/20 p-4">
                <div className="text-sm font-semibold">Promosyon Akışı</div>
                <div className="mt-1 text-sm text-white/70">
                  Bonus/turnuva detayları daha okunur.
                </div>
              </div>
            </div>
          </div>
        </section>

        {/* Quick routes */}
        <section className="grid gap-4 pb-10 md:grid-cols-3">
          <Card
            title="Spor Bahisleri"
            desc="Lig/maç filtreleri, canlı skor ve hızlı kupon."
            href="/sports"
          />
          <Card
            title="Casino"
            desc="Provider filtreleri, popüler oyunlar, yeni eklenenler."
            href="/casino"
          />
          <Card
            title="Canlı Casino"
            desc="Rulet, blackjack, baccarat; masalara hızlı erişim."
            href="/live-casino"
          />
        </section>

        {/* Footer */}
        <footer className="border-t border-white/10 py-10 text-sm text-white/60">
          <div className="flex flex-col gap-3 md:flex-row md:items-center md:justify-between">
            <div>© {new Date().getFullYear()} MadridBet — UI Redesign Demo</div>
            <div className="flex gap-4">
              <Link className="hover:text-white" href="/content/privacy">
                Gizlilik
              </Link>
              <Link className="hover:text-white" href="/content/terms">
                Kurallar
              </Link>
              <Link className="hover:text-white" href="/help">
                Destek
              </Link>
            </div>
          </div>
          <div className="mt-4 rounded-2xl border border-white/10 bg-white/5 p-4 text-white/70">
            18+ • Sorumlu oyun uyarısı burada sade biçimde gösterilir.
          </div>
        </footer>
      </main>
    </div>
  );
}
