# NEXT TECH

[English](README.md) | **日本語**

Next.js 16(App Router・Cache Components)+ React 19 + TypeScript + microCMS で作ったコーポレートサイトです。

![トップページ](docs/screenshots/top.jpg)

| About | Service | Blog |
| --- | --- | --- |
| ![About](docs/screenshots/about.jpg) | ![Service](docs/screenshots/service.jpg) | ![Blog](docs/screenshots/blog.jpg) |

## セットアップ

```bash
npm install
cp .env.example .env.local   # 値を書き込む
npm run dev
```

Node.js 24.x が必要です(`package.json` の `engines` を参照)。

### 環境変数

| 変数 | 用途 |
| --- | --- |
| `MICROCMS_SERVICE_DOMAIN` / `MICROCMS_API_KEY` | microCMS(エンドポイント `blogs`) |
| `MICROCMS_WEBHOOK_SECRET` | ブログのキャッシュを更新する microCMS の Webhook のシークレット |
| `CONTACT_TO_EMAIL` / `SMTP_*` | nodemailer でのお問い合わせメール(Server Action `app/actions/contact.ts`。Gmail はアプリパスワードを使う) |
| `RECAPTCHA_SECRET_KEY` / `NEXT_PUBLIC_RECAPTCHA_SITE_KEY` | reCAPTCHA v3(任意。未設定なら検証を省く) |

## microCMS のスキーマ(`blogs`)

`title`(テキスト)/ `content`(リッチエディタ)/ `eyecatch`(画像)/ `category`(`name` を持つコンテンツ参照)

## 構成

- `app/page.tsx` … トップページ
- `app/blog/page.tsx` … 記事一覧
- `app/articles/[id]/page.tsx` … 記事詳細(既存の記事は事前に生成し、新しい記事は最初のアクセス時に生成)
- `app/actions/contact.ts` … お問い合わせフォームの Server Action(nodemailer + 任意で reCAPTCHA v3)
- `app/api/revalidate/route.ts` … microCMS の Webhook → `revalidateTag('blogs')`
- `lib/microcms.ts` … microCMS のクライアント。`"use cache"` + `cacheLife('hours')` + `cacheTag('blogs')` でキャッシュ

## キャッシュ

ブログのデータは1時間キャッシュされます(Cache Components)。編集をすぐに反映したい時は、microCMS
(API 設定 → Webhook → カスタム通知)で `https://<your-domain>/api/revalidate` 宛ての Webhook を追加し、
`MICROCMS_WEBHOOK_SECRET` と同じシークレットを設定します。

## スクリプト

- `npm run dev` / `npm run build` / `npm start`
- `npm test` … Jest + Testing Library
- `npm run lint` … ESLint(flat config)
- `npm run typecheck` … ルートの型 + `tsc`
