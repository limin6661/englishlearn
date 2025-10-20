# EnglishLearn Platform Overview

## Web Application Routes

- **`/` – Home**
  - Highlights the product introduction and quick links to: Start Learning, Trial 10 Words, Membership Pricing, and Settings.
- **`/login` – Login**
  - Email one-time-password (OTP) login. In development the backend returns the OTP in the response for easier debugging.
- **`/study/:module/:dimension` – Study Workspace**
  - Default route: `/study/CET4/synonymous`. Requires authentication.
  - Supported dimensions: `synonymous`, `similar`, `derivation`, `topic`, `random`.
- **`/trial` – Trial Experience**
  - No login required. Walks the learner through a pre-bundled set of 10 sample words to quickly evaluate the spaced-repetition flow.
- **`/pricing` – Membership Pricing**
  - Explains subscription plans and provides an “Upgrade” action (authentication required).
- **`/membership` – Membership Center**
  - Displays current membership status and upgrade history (full functionality requires database access).
- **`/settings` – Settings**
  - Basic preference configuration.

## Backend API

- **Health Check**: `GET /health`
- **Authentication**:
  - `POST /api/auth/email/request-otp`
  - `POST /api/auth/email/login`
  - `GET /api/auth/me`
- **Study**:
  - `GET /api/study/plan`
  - `POST /api/study/feedback`
  - `GET /api/study/quota`
- **Membership**:
  - `GET /api/membership/status`
  - `POST /api/membership/upgrade`
  - `GET /api/membership/history`

## Word Group Memory UI Prototype

- `design/grouped-word-memory.html` 提供了基于组词记忆法的响应式网页设计稿，覆盖“词义相近、词形相近、词根扩展、主题归类”四大维度。
- 页面包含：
  - 顶部导航与引导 Hero 区域，支持移动端与桌面端布局。
  - 记忆维度卡片，采用栅格布局并具备键盘可访问性。
  - 左侧组别列表 + 右侧词卡详情的浏览面板，可通过导入 JSON 数据动态渲染。
  - 推荐学习流程板块，展示“探索—练习—巩固”三阶段。
- 内嵌示例脚本演示如何加载 JSON 结构，并在无数据时提供引导文案。

## Additional Notes

- When no database is configured, the backend falls back to an in-memory mode. Study and trial remain available, while membership upgrades require a database connection or mock logic.
- With the Docker quick-start, the frontend runs at `http://localhost:8080` and the backend API is available at `http://localhost:3000/api`.
