# Repository Guidelines

## Project Structure & Module Organization
- `src/app`: Next.js App Router (ör. `layout.tsx`, `page.tsx`, global stiller).
- `src/lib`: Yardımcı fonksiyonlar ve paylaşılabilir modüller (ör. `utils.ts`).
- `public`: Statik varlıklar (görseller, favicon).
- `next.config.ts`, `tsconfig.json`, `eslint.config.mjs`: Derleme ve araç ayarları.

Örnek: `src/app/(site)/page.tsx`, `src/lib/utils.ts`, `public/logo.svg`.

## Build, Test, and Development Commands
- `pnpm dev`: Geliştirme sunucusu (Turbopack) başlatır.
- `pnpm build`: Üretim için derler (Turbopack).
- `pnpm start`: Üretim derlemesini çalıştırır.
- `pnpm lint`: ESLint ile kodu denetler.

İlk kurulum: `pnpm install`.

## Coding Style & Naming Conventions
- Dil: TypeScript, React 19, Next.js 15, Tailwind 4.
- Girinti: 2 boşluk; tek tırnak, noktalı virgül kullanmayın (Next/ESLint varsayılanları).
- Dosya/klasör: kebab-case (`user-card.tsx`), React bileşenleri PascalCase (`UserCard.tsx`).
- Değişken/fonksiyon: camelCase; sabitler: UPPER_SNAKE_CASE.
- Yorumlar: Türkçe JSDoc ekleyin (ör. `/** Kullanıcıyı biçimlendirir */`).
- Modülerlik: Tek sorumluluk ilkesine uyun; `src/lib` içinde tekrar kullanılabilir yardımcılar tutun.

## Testing Guidelines
- Projede test altyapısı henüz tanımlı değil. Eklerken şunları önerin: Vitest/RTL veya Playwright.
- Konum: `src/__tests__` veya ilgili modülün yanında `*.test.ts(x)`.
- Komutlar eklendiğinde: `pnpm test`, `pnpm test:watch` (script olarak tanımlayın).

## Commit & Pull Request Guidelines
- Commit dili Türkçe ve kip: emir (ör. `Özellik: randevu listesi filtresi ekle`).
- Kısa özet ≤ 72 karakter; kapsam etiketi isteğe bağlı: `Düzelt: ...`, `Dokümantasyon: ...`.
- PR’lar: Amaç ve kapsam, ilgili issue bağlantısı, ekran görüntüsü/GIF (UI değiştiyse), test/etki notları.

## Security & Configuration
- Gizli bilgileri `.env.local` içinde tutun; Git’e eklemeyin.
- Yapılandırmaları `next.config.ts` ve `eslint.config.mjs` üzerinden yönetin.

## Agent-Specific Instructions
- Kullanıcı ile Türkçe iletişim kurun; işlem öncesi/sonrası kısa özet verin.
- shadcn bileşenleri eklerken shadcn MCP sunucusunu, teknik dokümanlar için Context7 MCP’yi kullanın.
- `/prompts:speckit.implement` verildiğinde ilgili dokümana göre kod üretin; build/link hatalarını yapıyı bozmadan giderin; başarılıysa Türkçe commit atın.

