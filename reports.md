MusicFlowAI — Master System Discovery, Deep Code Audit & Root Cause Analysis Report

Tarih: 2026-12-04
Kapsam: Salt-okunur (read-only) tam sistem keşfi, mimari dokümantasyon, çağrı zinciri analizi, kök neden incelemesi ve önceliklendirilmiş onarım yol haritası.
Kısıt Uyumu: Bu aşamada hiçbir kaynak kod, yapılandırma, bağımlılık, Task Scheduler görevi, D1 kaydı, R2 nesnesi veya auto_publish_enabled ayarı değiştirilmemiş; Worker/Pages deploy edilmemiş, Instagram/OAuth çağrısı yapılmamış, canlı renderer kuyruğa bağlanmamıştır. Yalnızca bu rapor dosyası (docs/MASTER_SYSTEM_DISCOVERY_REPORT_20261204.md) oluşturulmuştur.

1. Yönetici Özeti (Executive Summary)

MusicFlowAI; TanStack Start / React 19 + Tailwind v4 Frontend, Cloudflare Worker + D1 + R2 Backend ve Windows üzerinde çalışan yerel Remotion + FFmpeg Video Renderer katmanlarından oluşan dağıtık bir müzik içeriği otomasyon ve yayın platformudur.

Yapılan derin kod denetimi, statik tip/test/lint kontrolleri ve canlı D1/R2 salt-okunur incelemeleri sonucunda sistemde uçtan uca video üretim ve yayın akışını durduran birbiriyle bağlantılı kritik kırılmalar ve üretim güvenliği riskleri tespit edilmiştir:

MF-01 & MF-03 (Video Üretim ve Yayın Kilitlenmesi): Canlı D1'de bekleyen tek yeni iş olan video_1796390849315_bmyuwyhx (Wegh — Sana Vuruldum / Ulubatlı Hasan), 2026-12-04 17:51:48Z'de aktif bir poller tarafından claim edilmiş, ancak 3 saniye sonra (17:51:51Z) Deezer 30sn önizleme URL'sinin HTTP 403 dönmesi + /api/video/tracks/resolve yedek çağrısının ham başlık nedeniyle 404 alması sonucu kalıcı olarak blocked durumuna düşmüştür. Üstelik stageAudio aşaması, source_type='youtube' olan işlerde video klip indirilmeden önce zorunlu tutulmaktadır. Daha da kritik olarak: Worker'daki yeni iş oluşturma kodu yalnızca verification_level = 'metadata_only' | 'metadata_verified' üretirken, /approve ve /publish katmanları yalnızca 'content_verified' | 'manual_verified' değerlerini kabul etmektedir — dolayısıyla hiçbir yeni video işi onay ve yayın kapısından geçememektedir.
MF-02 (Windows Renderer Startup ve Çoklu Süreç Çakışması): renderer/.env, TaskScheduler_MusicFlowAI_Renderer_Updated.xml ve scripts/update-task-scheduler.ps1 dosyalarında RENDERER_ADMIN_TOKEN=dummy yer alırken, kullanıcının Windows ortam değişkeninde gerçek RENDERER_ADMIN_TOKEN (64 karakter) tanımlıdır. run-poller.ts içine dotenv/config eklendiği hâlde mevcut process.env değerini ezmediği için kullanıcı oturumu ile izole Task Scheduler oturumu arasında davranış ayrışmaktadır. scripts/startup.ps1 poller'ı başlatmamakta ve yanlış script önermektedir. Çalışma anında iki ayrı run-poller.ts (PID 3264 ve PID 7160) sürecinin aynı anda açık olduğu gözlenmiştir.
Güvenlik Kritik Bulgu (auto_publish_enabled): Önceki dokümantasyonda (docs/DEPLOY_20261204.md) 0 olduğu iddia edilmesine rağmen canlı D1 analytics_policies tablosunda (account_id='default') auto_publish_enabled = 1 durumundadır (updated_at: 2026-12-04T13:28:31.485Z). Cron yayın katmanı worker/src/production-safety.ts içindeki MUSICFLOW_LIVE_AUTO_PUBLISH_APPROVAL ve MUSICFLOW_LIVE_AUTO_PUBLISH_JOB_ID ortam değişkeni korumalarıyla durdurulsa da, veritabanı politikası ve UI/API katmanında ek kilitleme gereklidir.
MF-04 / MF-06 (Poster Eşleştirme ve Studio Canvas Render): track-match.ts içindeki songTitleMatches fonksiyonu noktalama işaretleri temizlendikten sonra split(" - ") arayan ölü kod içermektedir; normalizeVideoTitle ise [...], Lyric Video, feat. ve / ikili başlıklarını temizleyememektedir. poster.tsx içinde React #321 Hook kuralı düzeltilmiş olsa da readyRef.current bir kez true olduktan sonra hiç sıfırlanmadığı için şarkı, sanatçı, tema veya fotoğraf değiştiğinde poster yeniden çizilmemektedir ve start() animasyon döngüsü hiç çağrılmamaktadır.
MF-05 (Yayın Kuyruğu Silme & Reddetme Hatası): Publish/Queue ve Production Center ekranlarında bekleyen veya onay bekleyen işlerin silinmesi blockVideoJob üzerinden 409 veya renderer_instances.current_job_id FOREIGN KEY ihlali üzerinden 500 hatasına açıktır. Ek olarak Production Center'daki "Reddet" butonu (approveJob(id, false)) yanlışlıkla hâlâ approveVideoJob çağırmaktadır; Worker DELETE /api/video/jobs/:id ise R2 videolarını silmediği için R2'de yetim dosyalar birikmektedir (3 adet yetim video.mp4 doğrulandı).
MF-07 (Analytics Deadlock & not_collected): analytics_scheduler_locks tablosundaki 'instagram-sync' kilidi 2026-11-30 12:52:17 tarihinden beri süresiz kilitli kalmıştır (locked_until süresi kontrol edilmemekte ve finally bloğunda bırakılmamaktadır). POST /api/analytics/sync analytics_sync_sessions tablosuna hiç yazmazken GET /api/analytics/sync bu tablodan okumaktadır (sync_sess_cnt = 0). Instagram toplayıcı 12 metriğin yalnızca 5'ini sorgulayıp kalan 7'sini not_collected işaretlemektedir; Frontend ise metric.metric okuyup backend'in döndürdüğü metric_name alanını kaçırdığı için boş etiket basmaktadır.
Test / Build Sağlığı: Root (99/99) ve Worker (292/292) testleri ile typecheck geçmektedir; ancak Renderer typecheck (exit 2) ve npm test (2 test fail) renderer/test/helpers/minimal-server.ts dosyasındaki söz dizimi bozulması (\\]) nedeniyle kırık durumdadır. Root npm run lint ise eslint.config.mjs içindeki ignore kalıplarının alt klasörlerdeki node_modules ve .wrangler dizinlerini dışlamaması nedeniyle >2.5 dakika takılmakta; npx eslint src çalıştırıldığında 3 error, 34 warning çıkmaktadır.
2. Sistem Keşif ve Çalışma Ortamı Envanteri
2.1 Teknoloji Yığını ve Paket Yapısı
Katman	Dizin	Teknoloji / Sürüm	Görev
Frontend / Web Shell	/ (src/)	React 19, TanStack Start/Router/Query/Table, Tailwind CSS v4, Nitro (cloudflare-pages preset), Vite (0.0.0.0:8080), Zod v4	Stüdyo, Katalog, Playlist Import, Production Center, Queue, Analytics, Settings
Backend API & Cron	worker/	Cloudflare Workers, D1 (SQLite), R2 (musicflow-media), AES-GCM Crypto, Anthropic / NVIDIA NIM opsiyonel AI	REST API, OAuth yönetimi, D1/R2 orkestrasyonu, zamanlanmış cron (analytics, publishing)
Yerel Video Renderer	renderer/	Node 22 (--experimental-strip-types), Remotion, FFmpeg/FFprobe (D:\MusicFlowAI\Tools\FFmpeg\bin\), yt-dlp (C:\Python315\Scripts\yt-dlp.exe)	Worker'dan iş claim etme, klip/ses/kapak indirme ve doğrulama, MP4 render, imzalı R2 upload
Otomasyon & İşletim	scripts/	PowerShell (startup.ps1, shutdown.ps1, start-renderer.ps1, update-task-scheduler.ps1), Windows Task Scheduler	Başlatma, durdurma, Task Scheduler XML yönetimi, test güvenlik guard'ları
2.2 Doğrulanan CLI Araçları ve Yerel Ağ Durumu
Node.js / npm / npx: D:\MusicFlowAI\Tools\NodeJS\ (Node --experimental-strip-types destekli)
FFmpeg / FFprobe: D:\MusicFlowAI\Tools\FFmpeg\bin\
Python / yt-dlp: C:\Python315\python.exe / C:\Python315\Scripts\yt-dlp.exe
Git / Playwright / Wrangler: git, Playwright 1.62.0, Wrangler 4.156.0
Yerel Portlar (8080, 8787, 8765): Audit sırasında hiçbiri dinlemede değildir (Get-NetTCPConnection boş döndü).
Antigravity Plugin/MCP: list_plugin_accounts bağlı hesap bildirmedi; C:\Users\lenovo\.gemini\antigravity\mcp_config.json dosyası mevcut değil.
2.3 Kirli Çalışma Ağacı (Uncommitted Working Tree Changes)

git status / git diff incelemesinde depoda önceki oturumlardan kalma commit edilmemiş değişiklikler ve untracked dosyalar tespit edildi:

Değiştirilmiş: renderer/package.json (+ "dotenv": "^18.0.10"), renderer/package-lock.json, renderer/scripts/run-poller.ts (+ import "dotenv/config"), renderer/src/activation-guard.ts (PRODUCTION_ALLOWED_JOB_IDS içine "video_1796390849315_bmyuwyhx" eklendi), scripts/startup.ps1.
İzlenmeyen (untracked): TaskScheduler_MusicFlowAI_Renderer_Updated.xml, docs/*20261204*.
3. Üst Düzey Sistem Mimarisi & Veri Akışı

Temel Mimari Ayrım Notu: src/lib/musicflow/store.ts içerisindeki yerel localStorage akışı (eski statik poster kuyruğu items) ile worker/ + D1 üzerindeki video_jobs akışı kısmen iç içe geçmiştir. Queue (queue.tsx) sekmesi iki ayrı kuyruğu aynı ekranda göstermek zorunda kalmaktadır.

4. Frontend Mimarisi ve Ekran-Endpoint Haritası
4.1 Route ve Shell Yapısı
Router (src/router.tsx): getRouter() isimli named export ile TanStack Router kurulumunu yapar; defaultErrorComponent ve previewPathRewrite() sözleşmelerini korur.
Root Shell (src/routes/__root.tsx): <AuthProvider> ve <PreviewHostBridge /> ile belge kabuğunu kurar (src/styles.css Tailwind v4 ve color-scheme: dark içerir).
Ana Uygulama (src/routes/index.tsx -> src/components/musicflow/app.tsx): Tek sayfa içinde sekmeli mimari (Overview, Studio, ProductionCenter, PlaylistImport, Catalog, Genres, Artists, Queue, Analytics, Stats, Settings) kullanır.
4.2 Ekran Bazlı API Bağlantıları ve Durum Yönetimi
Ekran / Bileşen	Dosya	Bağlandığı Worker Endpointleri	State / Hata / Loading Yönetimi Riski
App Shell / Cloud Hook	src/components/musicflow/app.tsx, src/lib/musicflow/cloud.ts, cloud-store.ts	/api/status, /api/health, tüm cloud.* metotları	useCloud().run() tek paylaşımlı busy ve msg state'i kullanır; paralel component mount'larında yarış (race) ve mesaj ezilmesi oluşur.
Studio & VideoJobPanel	src/components/musicflow/studio.tsx	POST /api/video/jobs, POST /api/video/tracks/resolve, POST /api/preview, POST /api/video/jobs/:id/complete	handleRender ve handleUpload tanımlı olsa da UI'da handleRender'ı tetikleyen buton yoktur; "Yok (poster)" seçiliyken form sessiz no-op yapar.
Poster Canvas	src/components/musicflow/poster.tsx	İstemci tarafı Canvas + Deezer/Remote görsel yükleme (crossOrigin="anonymous")	readyRef.current hiç sıfırlanmadığı için spec/photoUrl güncellemeleri canvas'ı yeniden boyamaz; start() animasyon döngüsü ölü koddur.
Production Center	src/components/musicflow/production-center.tsx	GET /api/video/jobs, GET /api/renderer/status, POST /api/video/jobs, PUT /api/video/jobs/:id/approve, POST /api/video/jobs/:id/retry, POST /api/video/jobs/:id/publish	approveJob(id, false) ("Reddet") yanlışlıkla cloud.approveVideoJob çağırır (rejectVideoJob değil); tablo dar ekranlarda kesilir.
Publish / Video Queue	src/components/musicflow/queue.tsx	GET /api/video/jobs, PUT /api/video/jobs/:id/approve, /reject, /fail, POST /api/video/jobs/:id/retry, POST /api/video/jobs/:id/publish, DELETE /api/video/jobs/:id	awaiting_approval/approved işlerde blockVideoJob (409 hatası) tetikler; DELETE sonrası renderer_instances FK veya R2 yetimleri oluşur.
Playlist Import	src/components/musicflow/playlist-import.tsx	YouTube playlist çözümleme, track-match.ts / lookup.ts, POST /api/video/jobs	JSX içinde değerlendirilmemiş literal ${...} metinleri ve "parayı" yazım hatası var; !matched hatası manuel ve playlist akışında katıdır.
Catalog / Genres / Artists	catalog.tsx, genres.tsx, artists.tsx, src/lib/musicflow/lookup.ts	PUT /api/genres, PUT /api/handles, Deezer arama	lookup.ts:160-165 parça araması başarısız olunca birden fazla sanatçı adayında null dönerek görsel/metadata kaybına yol açar.
Analytics & Stats	src/components/musicflow/analytics.tsx, stats.tsx	GET /api/analytics/dashboard, POST /api/analytics/sync, GET /api/analytics/sync, GET/PUT /api/analytics/policy, POST /api/analytics/weekly-report, POST /api/analytics/research, POST /api/ai/analyze	metric.metric (undefined) vs metric_name uyuşmazlığı, ham JSON anahtarları (category_mix, engagementRate), not_collected ham statüsü, "default" genre parametresi hatası.
Settings	src/components/musicflow/settings-tab.tsx, settings.tsx	PUT /api/telegram, PUT /api/app-credentials/:platform, POST /api/oauth/:platform/*, DELETE /api/connections/..., POST /api/connections/.../validate, PUT /api/ai/providers, POST /api/accounts/*	auto_publish_enabled politika kontrolü UI ile Worker cron güvenliği arasında şeffaf görünürlük sağlamaz.
5. Cloudflare Worker Mimari ve Endpoint Envanteri
5.1 Giriş, CORS, Auth ve Rate Limiting (worker/src/index.ts)
Public Rotalar (Bearer Auth Dışı):
OPTIONS * (204, hasAllowedOrigin kontrolü)
GET /api/health (200 { ok: true })
GET /oauth/callback/:platform (302 ile env.APP_ORIGIN yönlendirmesi; code ve state query param olarak taşınır)
GET /media/posters/:genre/:file.png (R2 doğrudan public okuma, Cache-Control: public, max-age=86400)
PUT | HEAD /api/video/jobs/:id/upload?key=...&exp=...&sig=... (HMAC imzalı URL doğrulaması + hasAllowedOrigin)
GET /api/video/stream/:r2Key/token/:token (HMAC imzalı URL doğrulaması + Byte Range 206/200)
Bearer Auth (/api/*): safeEqual(auth, "Bearer " + env.ADMIN_TOKEN) ile sabit zamanlı karşılaştırma (worker/src/crypto.ts:45-52). Eksik/yanlış ise 401.
Rate Limiting (worker/src/rate-limit.ts): consume(clientKey(req), { windowMs: 60_000, limit: API_RATE_LIMIT }) bellek içi Map kullanır; Cloudflare isolate'ları arasında paylaşılmaz ve pruneRateLimits çağrılmadığı için bellek büyüme riski taşır.
Şema Hazırlık Kontrolü (worker/src/index.ts:300): Her yetkili /api/* isteğinde assertSchemaReady(env) çağrılır; eksik tablo/kolon varsa 503 SchemaNotReadyError döner.
5.2 Tam Worker API Endpoint Tablosu (worker/src/index.ts)
Endpoint	Method	Amaç	Authentication	D1 / R2 Etkisi	İlgili Dosya
/api/health	GET	Worker sağlık kontrolü	Yok	Yok	worker/src/index.ts:2142
/oauth/callback/:platform	GET	OAuth dönüşünü APP_ORIGIN'e iletme	Yok (read-only redirect)	Yok	worker/src/index.ts:2143
/media/posters/:key	GET	Public poster PNG servisi	Yok	R2 MEDIA.get	worker/src/index.ts:2158
/api/video/jobs/:id/upload	PUT, HEAD	İmzalı URL ile video yükleme / doğrulama	HMAC-SHA256 sig + Origin	R2 MEDIA.put / head, validateMp4Signature	worker/src/index.ts:187
/api/video/stream/:r2Key/token/:tok	GET	Instagram / istemci video stream (Range destekli)	HMAC-SHA256 token	R2 MEDIA.head / get	worker/src/index.ts:251
/api/analytics/legacy	GET, POST	Legacy yayın özeti / Clean-slate arşivleme	Bearer ADMIN_TOKEN	D1 analytics_legacy_*, posts	worker/src/index.ts:309-319
/api/analytics/dashboard	GET	Analytics özet dashboard verisi	Bearer ADMIN_TOKEN	D1 analytics_*, posts, ai_notes	worker/src/index.ts:321
/api/analytics/policy	GET, PUT	Otomasyon / auto_publish_enabled politikası	Bearer ADMIN_TOKEN	D1 analytics_policies R/W	worker/src/index.ts:326-353
/api/analytics/sync	POST, GET	Instagram metrik senkronizasyonu / oturum durumu	Bearer ADMIN_TOKEN	D1 analytics_scheduler_locks, analytics_*	worker/src/index.ts:355-486
/api/analytics/audit	GET	Yayın/pipeline denetim özeti	Bearer ADMIN_TOKEN	D1 R/O	worker/src/index.ts:488
/api/analytics/weekly-report	GET, POST	Haftalık rapor getir / üret	Bearer ADMIN_TOKEN	D1 analytics_weekly_reports	worker/src/index.ts:493-501
/api/analytics/research	POST	Sanatçı araştırması çalıştır	Bearer ADMIN_TOKEN	D1 analytics_artist_research	worker/src/index.ts:503
/api/analytics/experiments	POST	A/B deneyi başlat	Bearer ADMIN_TOKEN	D1 analytics_experiments	worker/src/index.ts:528
/api/analytics/experiments/:id/evaluate	POST	Deney sonucu hesapla	Bearer ADMIN_TOKEN	D1 analytics_experiment_results	worker/src/index.ts:547
/api/analytics/publications/:id/edit	POST	Yayın caption düzenleme kaydı	Bearer ADMIN_TOKEN	D1 analytics_publication_edits	worker/src/index.ts:552
/api/status	GET	Tüm genres, bağlantılar, ayarlar, loglar, AI durumu	Bearer ADMIN_TOKEN	D1 toplu okuma	worker/src/index.ts:560
/api/genres	PUT	Tür kanalı yapılandırması kaydet	Bearer ADMIN_TOKEN	D1 genres R/W	worker/src/index.ts:590
/api/telegram	PUT	Telegram bot token ayarla	Bearer ADMIN_TOKEN	D1 kv/ayarlar (şifreli)	worker/src/index.ts:604
/api/app-credentials/:platform	PUT	OAuth client ID/secret (AES-GCM şifreli) kaydet	Bearer ADMIN_TOKEN	D1 app_credentials	worker/src/index.ts:610
/api/oauth/:platform/start	POST	OAuth yetkilendirme URL üret	Bearer ADMIN_TOKEN	D1 oauth_states	worker/src/index.ts:621
/api/oauth/:platform/complete	POST	OAuth code exchange ve şifreli token kaydı	Bearer ADMIN_TOKEN	D1 connections	worker/src/index.ts:629
/api/connections/:genre/:platform	DELETE	Platform bağlantısını sil	Bearer ADMIN_TOKEN	D1 connections DELETE	worker/src/index.ts:640
/api/connections/:genre/:platform/validate	POST	Graph API ile token & IG hesabı doğrula	Bearer ADMIN_TOKEN	D1 connections UPDATE	worker/src/index.ts:646
/api/chart/refresh	POST	Tür YouTube/Deezer chart listesini yenile	Bearer ADMIN_TOKEN	D1 chart_entries	worker/src/index.ts:685
/api/chart/reset	POST	Chart kuyruğunu sıfırla	Bearer ADMIN_TOKEN	D1 chart_entries	worker/src/index.ts:693
/api/chart/retry-skipped	POST	Atlanan chart kayıtlarını tekrar dene	Bearer ADMIN_TOKEN	D1 chart_entries	worker/src/index.ts:796
/api/ai/analyze	POST	Tür bazlı Claude/AI etkileşim analizi	Bearer ADMIN_TOKEN	D1 ai_notes, posts	worker/src/index.ts:702
/api/ai/providers	PUT	AI sağlayıcılarını şifreli key ile güncelle	Bearer ADMIN_TOKEN	D1 ai_providers	worker/src/index.ts:711
/api/ai/providers/:id	DELETE	AI sağlayıcısı sil	Bearer ADMIN_TOKEN	D1 ai_providers DELETE	worker/src/index.ts:733
/api/ai/test/:id	POST	AI sağlayıcı bağlantı testi	Bearer ADMIN_TOKEN	D1 ai_providers UPDATE	worker/src/index.ts:739
/api/handles	PUT	Sanatçı Instagram handle eşlemesi	Bearer ADMIN_TOKEN	D1 handles	worker/src/index.ts:748
/api/stock/next	POST	Poster stoğu için sıradaki şarkılar	Bearer ADMIN_TOKEN	D1 chart_entries	worker/src/index.ts:756
/api/stock/upload	PUT	Üretilen poster PNG'sini R2 + D1'e kaydet	Bearer ADMIN_TOKEN	R2 MEDIA.put, D1 stock	worker/src/index.ts:776
/api/stock/clear	POST	Poster stoğunu temizle	Bearer ADMIN_TOKEN	D1 stock	worker/src/index.ts:790
/api/preview	POST	Caption/hashtag/AI önizlemesi üret	Bearer ADMIN_TOKEN	D1 ai_notes R/O	worker/src/index.ts:802
/api/autopilot	POST	Autopilot onayı ver / kapat	Bearer ADMIN_TOKEN	D1 genres	worker/src/index.ts:811
/api/run	POST	Manuel scheduler turu tetikle	Bearer ADMIN_TOKEN	D1/R2/IG	worker/src/index.ts:827
/api/video/jobs	GET, POST	Video işlerini listele / yeni iş oluştur	Bearer ADMIN_TOKEN	D1 video_jobs, video_job_content, video_open_job_claims	worker/src/index.ts:839, 870
/api/ig/media	GET, POST	Instagram medya listele / manuel paylaşım	Bearer ADMIN_TOKEN	Graph API, D1	worker/src/index.ts:1239, 1252
/api/video/tracks/resolve	POST	Sanatçı + parça -> Deezer kimlik çözümleme	Bearer ADMIN_TOKEN	Deezer API (D1 yok)	worker/src/index.ts:1377
/api/video/jobs/claim/next	POST	Renderer'a sıradaki pending işi kirala	Bearer ADMIN_TOKEN	D1 video_jobs, renderer_instances	worker/src/index.ts:1397
/api/video/jobs/upload-url	POST	R2 yüklemesi için imzalı URL üret	Bearer ADMIN_TOKEN	Yok (HMAC token üretir)	worker/src/index.ts:1437
/api/video/jobs/:id/heartbeat	POST	Render lease uzatma	Bearer ADMIN_TOKEN	D1 video_jobs	worker/src/index.ts:1465
/api/video/jobs/:id	GET	Tek video işi + asset/content detayları	Bearer ADMIN_TOKEN	D1 video_jobs	worker/src/index.ts:1490
/api/video/jobs/:id/complete	PUT	Render tamamlandı işaretle (awaiting_approval)	Bearer ADMIN_TOKEN	R2 head + MP4 check, D1 video_jobs & video_job_assets	worker/src/index.ts:1511
/api/video/jobs/:id/fail	PUT	İşi başarısız (pending/failed) veya blocked yap	Bearer ADMIN_TOKEN	D1 video_jobs, video_open_job_claims	worker/src/index.ts:1591
/api/video/jobs/:id/approve	PUT	İşi yayın için onayla (approved)	Bearer ADMIN_TOKEN	D1 video_jobs, analytics_policies	worker/src/index.ts:1637
/api/video/jobs/:id/reject	PUT	İşi reddet (rejected) ve claim bırak	Bearer ADMIN_TOKEN	D1 video_jobs, video_open_job_claims	worker/src/index.ts:1698
/api/video/jobs/:id/publish	POST	Instagram Reels / Video yayınla (published / publish_uncertain)	Bearer ADMIN_TOKEN	D1 video_jobs, publishing_claims, analytics_publications, Graph API	worker/src/index.ts:1727
/api/video/jobs/:id/resolve-publish	POST	publish_uncertain işi doğrula	Bearer ADMIN_TOKEN	D1 video_jobs, Graph API	worker/src/index.ts:1792
/api/video/jobs/:id/recover-container	POST	Yarım kalan IG container kurtar	Bearer ADMIN_TOKEN	D1 video_jobs, Graph API	worker/src/index.ts:1799
/api/video/jobs/:id/publish-container	POST	Hazır IG container'ı yayınla	Bearer ADMIN_TOKEN	D1 video_jobs, Graph API	worker/src/index.ts:1806
/api/video/jobs/:id/retry	POST	Başarısız / bloklu işi pending'e al	Bearer ADMIN_TOKEN	D1 video_jobs, video_open_job_claims	worker/src/index.ts:1812
/api/video/jobs/:id	DELETE	İşi D1'den sil (aktif claim dışı)	Bearer ADMIN_TOKEN	D1 video_job_content, video_job_assets, video_open_job_claims, video_jobs (R2 silmez!)	worker/src/index.ts:1859
/api/accounts	GET, POST	Çoklu hesap listele / oluştur	Bearer ADMIN_TOKEN	D1 accounts	worker/src/index.ts:1926-1956
/api/accounts/:id	GET, PUT, DELETE	Tekil hesap CRUD	Bearer ADMIN_TOKEN	D1 accounts	worker/src/index.ts:1958-1991
/api/accounts/settings	GET, PUT	Hesap ayarları	Bearer ADMIN_TOKEN	D1 account_settings	worker/src/index.ts:1993-2025
/api/accounts/platforms	GET, POST	Hesap-platform bağlantıları	Bearer ADMIN_TOKEN	D1 account_platforms	worker/src/index.ts:2027-2051
/api/renderer/heartbeat	POST	Renderer canlılık bildirimi	Bearer ADMIN_TOKEN	D1 renderer_instances UPSERT	worker/src/index.ts:2053
/api/renderer/status	GET	Tüm renderer örneklerini listele	Bearer ADMIN_TOKEN	D1 renderer_instances	worker/src/index.ts:2099
/api/renderer/:id	GET, DELETE	Tekil renderer detay / silme	Bearer ADMIN_TOKEN	D1 renderer_instances	worker/src/index.ts:2107-2129
6. D1 Veritabanı Denetimi (Şema, Migration ve Canlı Durum)
6.1 Migration Tutarsızlığı ve schema.sql Uyumsuzluğu
Migration Geçmişi (d1_migrations): Canlı üretim D1 veritabanında yalnızca 0001_ai_growth_analytics.sql (id=1, 2026-11-11 12:57:29) kayıtlıdır. worker/migrations/ altında bulunan 0002 ile 0007 arasındaki 6 migration dosyası d1_migrations içinde kayıtlı değildir (el ile veya runtime ensureSchema/ANALYTICS_SCHEMA_STATEMENTS yoluyla dışarıdan uygulanmış görünmektedir). Gelecekte wrangler d1 migrations apply çalıştırılırsa 0002..0007 çakışma riski taşır.
worker/schema.sql Eskimiş: worker/package.json içindeki db:init hâlâ schema.sql kullanmaktadır, ancak schema.sql sonraki migration'lardaki (0002..0007) birçok yeni tablo ve kolonu (video_jobs.match_status, verification_level, rights_status, source_video_id, clip_start_seconds, analytics_* tabloları vb.) geriden takip etmektedir.
PRAGMA foreign_keys ve FK Eksiklikleri: Canlı D1'de foreign_keys = 1 aktiftir. sqlite_master sorgusu video_jobs(id)'ye FOREIGN KEY ile bağlı 3 tablo olduğunu doğrulamıştır:
renderer_instances(current_job_id) REFERENCES video_jobs(id) (ON DELETE yok)
video_job_assets(job_id) REFERENCES video_jobs(id) (ON DELETE yok)
video_open_job_claims(job_id) REFERENCES video_jobs(id) (ON DELETE yok) Buna karşın video_job_content, analytics_publications, publishing_claims ve logs tabloları FK tanımlamaz -> silme sonrası yetim kayıt riski doğar, renderer_instances.current_job_id ise silme anında FOREIGN KEY constraint failed riski oluşturur.
6.2 Canlı Production D1 Salt-Okunur Kanıt Özeti
analytics_policies (account_id='default'): auto_publish_enabled = 1, ai_optimization_enabled = 1, stats_collection_enabled = 1, first_approval_job_id = 'ced3d1a9-5456-4bf5-abc4-7b141434caa3', first_approved_at = '2026-11-18 05:02:35', updated_at = '2026-12-04T13:28:31.485Z'.
video_jobs (Toplam 2 kayıt):
video_1796390849315_bmyuwyhx: Wegh — Sana Vuruldum / Ulubatlı Hasan (Official Music Video) | status='blocked', match_status='verified', verification_level='metadata_verified', rights_status='verified', youtube_verified=1, source_type='youtube', source_video_id='l6CkGrd3tcA', provider_track_id='2815901242', attempts=1, tries=0, r2_key=null, error='Ses onizlemesi indirilemedi (HTTP 403).', blocked_reason='Ses onizlemesi indirilemedi (HTTP 403).'.
ced3d1a9-5456-4bf5-abc4-7b141434caa3: BLOK3 - KUSURA BAKMA | status='publish_uncertain', match_status=null, verification_level=null, rights_status='verified', r2_key='jobs/default/ced3d1a9-5456-4bf5-abc4-7b141434caa3/video.mp4'.
renderer_instances (2 kayıt):
renderer-1794539001494: status='online', last_heartbeat_at='2026-11-13T03:03:22.783Z' (21 gündür stale olmasına rağmen hâlâ online).
renderer-DESKTOP-TSSRHDA: account_id='default', current_job_id=null, status='online', last_heartbeat_at='2026-12-04T17:55:48.259Z' (audit sırasında aktif heartbeat gönderiyordu).
analytics_scheduler_locks: 1 takılı kilit: lock_name='instagram-sync', owner='sync-85049ed0-2903-4a40-ba31-2d99e0350456', locked_until='2026-11-30 13:02:17', acquired_at='2026-11-30 12:52:17'.
analytics_metric_availability (12 kayıt): comments, likes, reach (available, 2026-12-04T17:30:15.168Z); saves, shares (available, 2026-11-30T12:52:20.611Z); kalan 7 metrik (average_watch_time_seconds, followers_gained, impressions, plays, profile_activity, total_watch_time_seconds, views) 2026-11-30T12:52:20.611Z'den beri not_collected.
Diğer Sayımlar: posts=69, post_stats=32, analytics_publications=51, analytics_metric_snapshots=1496, analytics_sync_sessions=0, video_open_job_claims=0, publishing_claims=1, analytics_legacy_publications=0, genres=1 (rap), connections=1 (rap/instagram, verified, ig_user_id=1505303312657318, instagram_username=null).
Son Loglar (logs #383–392): video_1796390849315_bmyuwyhx 13:27:32Z'de oluşturuldu -> 13:34:57Z'de manuel blocked -> 13:35:45Z'de retry -> 17:51:48.205Z'de yerel renderer tarafından claim edildi -> 17:51:51.098Z'de Ses onizlemesi indirilemedi (HTTP 403) hatasıyla blocked durumuna düştü.
7. R2 Storage Denetimi (musicflow-media)

Cloudflare R2 REST API üzerinden yapılan salt-okunur listeleme (90 nesne, tek sayfa):

_fonts/: 2 nesne
accounts/: 4 nesne
posters/: 80 nesne (public /media/posters/... üzerinden servis edilir; kimlik doğrulama yok)
jobs/: 4 nesne, ancak canlı video_jobs tablosunda yalnızca 1 geçerli r2_key vardır -> 3 adet yetim R2 video nesnesi:
jobs/default/ced3d1a9-5456-4bf5-abc4-7b141434caa3/video.mp4 (18,991,804 bayt — D1'deki ced3d1a9... işine bağlı)
jobs/default/test_video_pipeline/video.mp4 (32,979,914 bayt — YETİM / D1'de yok)
jobs/default/video_1795196473653_3reklwpk/video.mp4 (24,313,548 bayt — YETİM / D1'de yok)
jobs/default/video_1795197866937_03i267aa/video.mp4 (3 bayt — BOZUK & YETİM / D1'de yok)

R2 Güvenlik & Bütünlük Bulguları:

DELETE /api/video/jobs/:id R2'daki jobs/<accountId>/<jobId>/video.mp4 nesnesini hiç silmez.
media-signing.ts:25 HMAC imza anahtarını ayrı bir MEDIA_SIGNING_SECRET yerine doğrudan env.ADMIN_TOKEN üzerinden türetir; ADMIN_TOKEN rotasyonu tüm mevcut imzalı stream URL'lerini bozar.
8. Renderer ve Windows Başlatma Denetimi (10 Kritik Soru)
Renderer canlı Worker'a bağlanabilecek şekilde yapılandırılmış mı?
Kısmen / Çelişkili. renderer/.env içinde RENDERER_WORKER_URL=https://musicflow-worker.burakbiskici.workers.dev, RENDERER_ENABLE_POLLER=1, RENDERER_TEST_MODE=0, RENDERER_LIVE_TEST_JOB_ID=video_1796390849315_bmyuwyhx yazılıdır; ancak renderer/.env içinde RENDERER_ADMIN_TOKEN=dummy (<len=5>) bulunmaktadır. Aynı makinedeki Windows User ortam değişkeninde gerçek 64 karakterlik RENDERER_ADMIN_TOKEN bulunduğu ve dotenv/config mevcut ortam değişkenlerini ezmediği için kullanıcının terminalinden veya kalıtım alan görevden çalıştırıldığında canlı Worker'a bağlanabilmektedir (audit sırasında 2 process canlıya bağlıydı: PID 3264 ve PID 7160); ancak izole/SYSTEM veya temiz bir ortamda dummy token ile 401 Yetkisiz alacaktır.
Renderer hangi koşullarda job claim edebiliyor?
renderer/src/activation-guard.ts:
RENDERER_TEST_MODE === "1" ise RENDERER_ENABLE_POLLER === "1" ve workerUrl loopback (127.0.0.1/localhost) olmalı (line 25).
Canlı modda (RENDERER_TEST_MODE !== "1"): yalnızca RENDERER_ENABLE_POLLER === "1" ve RENDERER_LIVE_TEST_JOB_ID değerinin PRODUCTION_ALLOWED_JOB_IDS setinde bulunması (uncommitted değişiklik ile şu an video_1796390849315_bmyuwyhx bu sette) durumunda açılır.
Production activation guard neden devreye giriyor?
RENDERER_ENABLE_POLLER !== "1" veya RENDERER_LIVE_TEST_JOB_ID boş/izin verilen sette değilse activation-guard.ts:53 "Canlı poller kapalı: Worker tek-job allowlist sözleşmesi ve ayrı aktivasyon onayı gerekli." hatası fırlatarak süreci exit code 1 ile hemen kapatır (Nitekim canlı Task Scheduler son çalıştırmasında 12/04/2026 16:39:39 LastTaskResult=1 vermiştir).
Tek-job allowlist mevcut mu?
Sadece Renderer tarafında (uncommitted); Worker tarafında YOK. worker/src/index.ts:1397-1434 (POST /api/video/jobs/claim/next) yalnızca { account_id, renderer_id } alır; tek-job allowlist kontrolü, match_status filtresi veya rights_status filtresi uygulamaz. Herhangi başka bir poller/istemci kuyruktaki tüm pending işleri claim edebilir.
Local Worker ile production Worker ayrımı güvenli mi?
Hayır. Test helper'ı (renderer/test/helpers/minimal-server.ts) bozuktur, renderer/.env hem canlı URL hem dummy token taşır, dotenv/config kabuk ortamına göre sessizce farklı token kullanır ve Worker tarafında test/prod ayrımı yoktur.
Render başarısız olduğunda job nasıl işaretleniyor?
renderer/src/poll.ts:396: IdentityError (ör. HTTP 403 audio hatası veya doğrulanmamış görsel) veya tries >= MAX_JOB_RETRIES durumunda PUT /api/video/jobs/:id/fail { blocked: true, reason } çağrılır ve iş tek denemede (attempts=1) kalıcı blocked durumuna alınır. Geçici hatalarda pending bırakılıp retry sayacı artırılır.
R2 upload başarısız olduğunda ne oluyor?
renderer/src/upload.ts ve poll.ts upload başarısızlığını fırlatır -> reportFailure işin lease'ini bırakıp retry'a döndürür; ancak kısmi veya eski upload kalıntıları varsa R2 temizliği yapılmaz. Ayrıca complete aşamasında Worker validateMp4Signature çalıştırır (jobs/default/video_1795197866937_03i267aa/video.mp4 3 baytlık bozuk dosyanın R2'da kalmış olması geçmiş upload validation eksikliğine veya doğrudan upload testine işarettir).
Renderer yeniden başladığında yarım kalan işler nasıl ele alınıyor?
poll.ts + Worker claim/next lease_expires_at kontrolü yapar; lease süresi dolduğunda başka veya yeniden başlayan renderer işi tekrar claim edebilir (heartbeat her aralıkta lease uzatır). Ancak Windows tarafında tek-instance kilidi veya PID guard olmadığı için şu an iki poller (PID 3264 & PID 7160) aynı anda çalışmaktadır.
Aynı job'ın iki renderer tarafından alınması engelleniyor mu?
Worker/D1 seviyesinde evet (atomik lease UPDATE ... WHERE status='pending' OR lease_expires_at < now), ancak yerel süreç seviyesinde hayır. Aynı hostta birden fazla run-poller.ts başlatılabilir; birbirleriyle aynı job'ı alamasalar bile kuyruktaki farklı işleri veya yenilenen denemeleri çifte poller olarak çekerler, renderer_instances tablosunu kirletirler.
Task Scheduler başlatma komutu ve çalışma dizini doğru mu?
Canlı Windows Task Scheduler \MusicFlowAI Renderer:
<Command>D:\MusicFlowAI\Tools\NodeJS\node.exe</Command> (Doğru)
<Arguments>--experimental-strip-types D:\MusicFlowAI\renderer\scripts\run-poller.ts</Arguments> (Doğru)
<WorkingDirectory>D:\MusicFlowAI\renderer</WorkingDirectory> (Doğru)
Ancak: Canlı görevde <EnvironmentVariables> yoktur (TaskScheduler_MusicFlowAI_Renderer_Updated.xml içindeki <EnvironmentVariables> ise Task Scheduler v1.2 şemasında <Exec> içinde geçersiz konumlandırılmıştır ve dummy token içerir). Ayrıca scripts/start-renderer.ps1 eski MusicFlowRenderer görevi ve var olmayan/eski renderer/dist/poll.js yolunu hedefleyerek çakışmaktadır.
9. Öncelikli Mevcut Hatalar (MF-01 — MF-08) & Yeni Keşfedilen Hatalar (MF-09+)
MF-01: Renderer Canlı Kuyruk Bağlantısı — "Render bekliyor — video dosyası henüz üretilmedi."
Alan	Detay
Finding ID	MF-01
Severity	Critical (P0)
Status	Confirmed (Canlı D1 + log + kod ile doğrulandı)
Affected files	renderer/src/activation-guard.ts, renderer/scripts/run-poller.ts, renderer/src/poll.ts, worker/src/index.ts, src/components/musicflow/queue.tsx
Evidence	Canlı D1 video_1796390849315_bmyuwyhx logs (#383–392): 13:27:32Z oluşturuldu -> 17:51:48.205Z'de renderer-DESKTOP-TSSRHDA (PID 7160) işi claim etti -> 17:51:51.098Z'de HTTP 403 audio preview hatası ile status='blocked', r2_key=null oldu. Worker claim/next (worker/src/index.ts:1397-1434) allowlist/doğrulama filtresi içermiyor.
Root cause	İki aşamalı zincir: (1) Öncesinde activation-guard.ts allowlist boşken poller hiç başlamıyordu (exit 1). (2) Uncommitted allowlist eklenip poller bağlandığında ise MF-03 (HTTP 403 Deezer önizleme URL süresi dolumu + resolveTrack 404 + stageAudio'nun video klipten önce koşması) işi anında blocked yaptı; Frontend Queue ise r2_key == null için "Render bekliyor..." / hata durumu gösteriyor.
Impact	Hiçbir yeni video işi üretilip R2'ya yüklenemiyor; yayın hattı tamamen durmuş durumda.
Recommended fix	(1) Worker claim/next'e güvenli allowlist/doğrulama sözleşmesi ekleyin (worker tarafında da korunmalı). (2) MF-03 ses/klip boru hattını düzeltin. (3) Queue UI'da blocked ve pending metinlerini/nedenlerini net ayırın.
Regression risk	Orta — Worker claim sorgu değişiklikleri renderer contract testlerini etkiler.
Verification	POST /claim/next contract testleri + kontrollü tek job render + D1 r2_key ve status='awaiting_approval' doğrulaması.
MF-02: Windows Renderer Startup (CMD Açılmaması / 0.5sn'de Kapanma)
Alan	Detay
Finding ID	MF-02
Severity	High (P0)
Status	Confirmed (Canlı Task Scheduler + süreç listesi + script kodlarıyla doğrulandı)
Affected files	renderer/scripts/run-poller.ts, renderer/src/activation-guard.ts, renderer/.env, scripts/startup.ps1, scripts/shutdown.ps1, scripts/start-renderer.ps1, scripts/update-task-scheduler.ps1, TaskScheduler_MusicFlowAI_Renderer_Updated.xml
Evidence	Canlı \MusicFlowAI Renderer görevi LastTaskResult=1 (12/04/2026 16:39:39); TaskScheduler_MusicFlowAI_Renderer_Updated.xml:38-67 geçersiz XML şeması (<EnvironmentVariables> inside <Exec>) + RENDERER_ADMIN_TOKEN=dummy içeriyor; scripts/startup.ps1:132-190 poller başlatmıyor ve yanlışlıkla npm run integration (run-poster-video.ts) öneriyor; scripts/start-renderer.ps1:37-43 farklı isimde MusicFlowRenderer / dist/poll.js oluşturuyor; hostta iki eşzamanlı run-poller.ts (PID 3264, PID 7160) çalışıyor.
Root cause	(1) activation-guard.ts env değişkenleri veya RENDERER_LIVE_TEST_JOB_ID eksik/uyumsuz olduğunda exception fırlatıp 0.5sn içinde exit 1 ile kapanıyor; stdout/stderr kalıcı log dosyasına yönlendirilmediği için kullanıcı pencere kapanınca hatayı göremiyor. (2) dotenv/config mevcut shell ortamındaki RENDERER_ADMIN_TOKEN'ı ezmiyor ama Task Scheduler veya temiz shell'de renderer/.env'deki dummy token aktif oluyor. (3) Çoklu poller'ı önleyen yerel lock/singleton yok.
Impact	Bilgisayar açılışında veya elle çalıştırmada tutarsız başlatma, dummy token ile sessiz 401/çökme, veya farkında olmadan çift poller prosesi çalışma riski.
Recommended fix	(1) Tek bir kanonik Windows başlatıcı script + döner log dosyası (renderer/logs/poller.log) + tek-instance lock dosyası/mutex ekleyin. (2) TaskScheduler_MusicFlowAI_Renderer_Updated.xml'deki geçersiz <EnvironmentVariables> bloğunu düzeltin ve tüm dummy token kalıntılarını temizleyin. (3) startup.ps1 ve eski start-renderer.ps1 scriptlerini tek sözleşmede birleştirin.
Regression risk	Düşük-Orta — Yerel Windows görev tanımı değişeceği için mevcut süreçler durdurulup tekil başlatılmalı.
Verification	node.exe --experimental-strip-types scripts/run-poller.ts izole env ile poll.log çıktısı + ikinci başlatmada singleton koruması testi.
MF-03: Video Oluşturma, YouTube URL (l6CkGrd3tcA), Deezer HTTP 403 & Onay/Yayın Kilitlenmesi
Alan	Detay
Finding ID	MF-03
Severity	Critical (P0)
Status	Confirmed (Canlı D1 + logs + Worker & Renderer kaynak kodu)
Affected files	renderer/src/poll.ts:576-606, worker/src/index.ts:961-1141, 1377-1393, worker/src/analytics/policy-store.ts:98-107, worker/src/analytics/publishing.ts:111-113, renderer/src/PosterComposition.tsx:125-167, renderer/src/PosterFrame.tsx:148-184
Evidence	(a) video_1796390849315_bmyuwyhx source_type='youtube', source_video_id='l6CkGrd3tcA', provider_track_id='2815901242' olmasına rağmen poll.ts:576-606 önce audioPreviewUrl (Deezer CDN) indirmeyi denedi ve HTTP 403 aldı; fallback olarak çağırdığı POST /api/video/tracks/resolve (worker/src/index.ts:1377-1393) ham başlığı ("Sana Vuruldum / Ulubatlı Hasan (Official Music Video)") provider_track_id olmadan gönderdiği için 404 aldı, poll.ts:597 hatayı yuttu ve işi blocked yaptı. (b) worker/src/index.ts:1082-1141 yalnızca 'metadata_only' veya 'metadata_verified' atarken policy-store.ts:105-107 ve publishing.ts:111-113 yalnızca `'content_verified'
Root cause	(1) Deezer preview URL'leri zaman damgalı/imzalı (exp=) ve kısa ömürlüdür; iş oluşturulurken saklanan URL render anında 403 döner. (2) YouTube klip (yt-dlp) zaten tam klip sesini taşımasına rağmen stageAudio klipten önce ve Deezer'a bağımlı koşmaktadır. (3) resolveTrackIdentity fallback'inde provider_track_id gönderilmez ve başlık normalize edilmez. (4) verification_level üretici ile tüketici sözleşmesi tamamen kopuktur (kimse 'content_verified'/'manual_verified' üretmiyor).
Impact	YouTube URL'si ve Deezer ID'si doğrulanmış videolar dahi render edilemiyor; render edilse bile onay/yayın kapısından (409 / policy block) geçemez ve video klip katmanı PosterFrame altında gizlenirdi.
Recommended fix	(1) resolveTrack isteğine providerTrackId ekleyin ve Worker tarafında başlık normalizasyonu ile taze Deezer preview URL çekin. (2) source_type='youtube' olduğunda önce klibi indirip FFmpeg ile klipten ses ayıklama veya görsel/ses katmanını ayrıştırma desteği ekleyin; geçici 403'ü tek denemede kalıcı blocked yapmayın. (3) verification_level sözleşmesini Worker ve policy-store/publishing arasında hizalayın. (4) PosterComposition.tsx içinde videoSrc varken PosterFrame arkaplanını şeffaf/overlay moduna alıp <Video muted> kullanın.
Regression risk	Yüksek — Render çıktısı, telif/kimlik doğrulama kuralları ve yayın güvenlik kapılarını doğrudan etkiler.
Verification	l6CkGrd3tcA metadata çözümleme testi, süresi dolmuş preview fallback unit testi, PosterComposition visual test ve /approve -> /publish entegrasyon testi.
MF-04: Manuel Poster Oluşturma — "Bu parça için güvenilir eşleşme bulunamadı"
Alan	Detay
Finding ID	MF-04
Severity	High (P1)
Status	Confirmed (Kod incelemesi + npx eslint src bulgusuyla doğrulandı)
Affected files	src/lib/musicflow/track-match.ts:102-110, 178-198, src/lib/musicflow/lookup.ts:160-165, 193, src/components/musicflow/playlist-import.tsx:366, src/components/musicflow/studio.tsx, worker/src/index.ts:961-981
Evidence	track-match.ts:102-110 içinde songTitleMatches önce normalizeName ile tüm - karakterlerini boşluğa çevirir, sonra c.split(" - ")[0] arar (ölü kod). normalizeVideoTitle (178-198) yalnızca sondaki `Official Music Video
Root cause	Manuel poster üretimi ve stüdyo araması ile katı otomatik YouTube->video boru hattı arasında eşleştirme ve fallback kuralları net ayrıştırılmamış; başlık temizleme ve eşleştirme fonksiyonlarında normalizasyon sırası hatalı.
Impact	Geçerli Türkçe rap / YouTube başlıklarında (feat., [...], ikili parça adı /) sanatçı/parça eşleşmesi başarısız oluyor; kullanıcı manuel posterde fotoğraf ve metadata alamıyor.
Recommended fix	(1) songTitleMatches içindeki split(" - ") mantığını normalizeName öncesine taşıyın. (2) normalizeVideoTitle için parantez içi etiketler, feat./ft., / split ve case-insensitive (toLocaleLowerCase('tr-TR')) sanatçı öneki temizliği ekleyin (Worker ile paylaşın). (3) Manuel poster modunda kataloğun bulunamamasını sert blok yerine kullanıcı onaylı manuel görsel/metin moduna ayırın; otomatik video üretimini katı tutun.
Regression risk	Orta — Gevşetilen eşleştirme yanlış sanatçı kapağı riskini artırabilir; bu yüzden yalnızca manuel poster ile otomatik video hattı kesin ayrılmalı.
Verification	track-match.ts birim testlerine "Wegh - Sana Vuruldum / Ulubatlı Hasan (Official Music Video)", feat., [Lyric Video] vakalarını ekleyip doğrulama.
MF-05: Yayın Kuyruğunda Silme & Reddetme Hatası ve R2 Yetim Nesneleri
Alan	Detay
Finding ID	MF-05
Severity	High (P1)
Status	Confirmed (queue.tsx, production-center.tsx, worker/src/index.ts:1859-1922 ve canlı D1/R2 verisiyle doğrulandı)
Affected files	src/components/musicflow/queue.tsx:169-209, src/components/musicflow/production-center.tsx:105-111, 252, worker/src/index.ts:1859-1922, worker/src/job-lifecycle.ts:50
Evidence	(1) queue.tsx:169-209: pending/rendering/awaiting_approval/approved işlerde isDeletable false olduğu için silme isteği cloud.blockVideoJob (PUT /fail { blocked: true }) çağırır; awaiting_approval/approved durumları ALLOWED.block = ["rendering", "pending"] kuralına çarpıp 409 Conflict fırlatır! (2) DELETE /api/video/jobs/:id (worker/src/index.ts:1859-1922) published_tracks tablosunu var olmayan kolonlarla (instagram_container_id/instagram_media_id) sorguladığı tespit edildi (ve hasPublishedTrack kontrolü atlanır), ayrıca renderer_instances.current_job_id temizlenmediği için canlı D1'deki FOREIGN KEY (current_job_id) REFERENCES video_jobs(id) kuralı 500 hatasına yol açar. (3) Worker DELETE R2'daki jobs/.../video.mp4 dosyasını silmez -> canlı R2'da 3 yetim dosya doğrulandı. (4) production-center.tsx:105-111: approveJob(id, false) ("Reddet") butonu hâlâ cloud.approveVideoJob çağırıyor (rejectVideoJob değil).
Root cause	Yaşam döngüsü durum makinesi (block vs reject vs delete), FK şema bağımlılıkları ve Frontend silme/reddetme handler'ları senkronize edilmemiş.
Impact	Kullanıcı kuyruktaki işleri silemiyor, Production Center'da reddetmek isterken onaylıyor/hata alıyor ve D1/R2 yetim kalıntıları birikiyor.
Recommended fix	(1) DELETE /api/video/jobs/:id içinde published olmayan ve aktif lease'de bulunmayan (pending, blocked, failed, rejected, awaiting_approval, approved) işler için tutarlı silme veya reject + delete akışı tanımlayın. (2) Batch DELETE öncesinde UPDATE renderer_instances SET current_job_id = NULL WHERE current_job_id = ? ve R2 env.MEDIA.delete(...) ekleyin; published_tracks sorgusunu gerçek şema kolonlarıyla düzeltin. (3) production-center.tsx approveJob(id, false) akışını cloud.rejectVideoJob olarak düzeltin.
Regression risk	Orta — Yanlışlıkla aktif render veya yayınlanmış kaydın silinmemesi için durum kilidi korunmalı.
Verification	Worker DELETE entegrasyon testi (renderer_instances.current_job_id FK set edilmişken + awaiting_approval/blocked durumlarında + R2 mock delete doğrulaması).
MF-06: Poster Render, React #321 ve Yeniden Çizim Döngüsü
Alan	Detay
Finding ID	MF-06
Severity	High (P1)
Status	Confirmed (poster.tsx, studio.tsx ve npx eslint src uyarısıyla doğrulandı)
Affected files	src/components/musicflow/poster.tsx:21-127, src/components/musicflow/studio.tsx:680-683
Evidence	(1) fontTimeoutRef bileşen kökünde olduğu için geçmiş React #321 Invalid Hook Call düzeltmesi kodda mevcuttur (poster.tsx:22). (2) Ancak aktif hata: readyRef.current ilk boyamada true yapılır ve sonraki useEffect çalışmalarında hiç sıfırlanmaz; run() (83, 93) if (!readyRef.current) paint(1) kontrolü yaptığı için ilk render'dan sonra hiçbir spec (sanatçı/parça/tema/palet/söz) değişikliği veya sonradan yüklenen photoUrl (img.onload) canvas'ı güncellemez. (3) start() (55-71) animasyon döngüsü hiç çağrılmaz (eslint: 'start' is assigned a value but never used). (4) photoUrl varken run() hem hemen (115) hem img.onload'da (106) çağrılır ve document.fonts.ready.then içinde cancelled kontrolü eksiktir.
Root cause	İlk yükleme guard'ı (readyRef.current) onReady bildirimi yerine tüm canvas boyamalarını engellemek için kullanılmış; useEffect temizliği ve bağımlılık listesi (paint) eksik bırakılmış.
Impact	Stüdyoda kullanıcı sanatçı, parça, fotoğraf veya tema değiştirdiğinde poster önizlemesi güncellenmez; animasyon/hareket önizlemeleri çalışmaz.
Recommended fix	paint() her spec/photo değişiminde koşmalı; readyRef yalnızca onReady() callback'ini bir kez tetiklemek (veya spec/photo değiştiğinde doğru ready state'ini yönetmek) için kullanılmalı, document.fonts.ready içinde if (cancelled) return kontrolü yapılmalı ve motion !== "yok" iken start() çağrılmalıdır.
Regression risk	Düşük — Yalnızca poster.tsx ve studio.tsx görsel yaşam döngüsünü etkiler.
Verification	poster.tsx RTL/Playwright testinde spec ve photoUrl değişimi sonrası canvas piksel değişimi ve console hatası yokluğu doğrulanmalı.
MF-07: Analytics not_collected, Kilit Deadlock'u ve Alan Adı Uyumsuzluğu
Alan	Detay
Finding ID	MF-07
Severity	High (P1)
Status	Confirmed (Canlı D1 analytics_scheduler_locks & analytics_metric_availability + Worker/Frontend kodu ile doğrulandı)
Affected files	worker/src/index.ts:355-486, worker/src/analytics/collectors/instagram.ts:252, 301-328, 419-555, worker/src/analytics/dashboard.ts:118, 222, src/components/musicflow/analytics.tsx:61-62, 152, 386, 390
Evidence	(1) Canlı D1 analytics_scheduler_locks: 'instagram-sync' satırı 2026-11-30 12:52:17'den beri kilitli; POST /api/analytics/sync (worker/src/index.ts:364-374) ON CONFLICT(lock_name) DO NOTHING kullanıyor ve locked_until süresinin dolup dolmadığına bakmıyor, ayrıca try/finally serbest bırakması yok. (2) POST /api/analytics/sync analytics_sync_sessions tablosuna hiç yazmazken GET /api/analytics/sync (468-486) o tablodan okur (sync_sess_cnt=0). (3) instagram.ts:252 sadece reach,likes,comments,shares,saved çeker; kalan 7 metriği (views, impressions, plays, total_watch_time_seconds, average_watch_time_seconds, followers_gained, profile_activity) hiç sorgulamayıp topluca not_collected yazar. (4) dashboard.ts:118 UTC saati (getUTCHours()) kullanır (İstanbul UTC+3 yerine). (5) analytics.tsx:386 metric.metric okur ama backend metric_name döner -> UI boş başlık basar; analytics.tsx:152 ise genre yerine "default" geçirir.
Root cause	Dağıtık kilit mekanizması lease/expire mantığı olmadan yazılmış; senkronizasyon oturum tablosu ile endpoint ayrışmış; UI ve backend metrik DTO alanları uyumsuz bırakılmış.
Impact	Manuel analytics sync 409/kilit nedeniyle ilerlemiyor, 7 metrik kalıcı not_collected gösteriyor, saat dilimi ve genre analizi yanlış çalışıyor, UI ham ve eksik etiket gösteriyor.
Recommended fix	(1) Lock alımında WHERE locked_until < ? güncellemesi ve try/finally release ekleyin; eski takılı kilidi süresi dolduğunda devralın. (2) POST ve GET /api/analytics/sync için ortak analytics_sync_sessions akışını bağlayın. (3) Reels/Media insights sorgusuna desteklenen ek metrikleri (views/plays/total_interactions) dahil edin ve API sınırlarını medya türüne göre açıklayıcı gösterin. (4) analytics.tsx metric_name okumalı ve aktif tür ID'sini ("rap" vb.) göndermeli; dashboard.ts Europe/Istanbul saatini kullanmalıdır.
Regression risk	Orta — Graph API metrik adları IG API sürümüne duyarlıdır (plays vs views deprecation); API hata dönüşünde api_error ayrımı korunmalı.
Verification	Süresi dolmuş lock recovery birim testi + analytics.tsx DTO render testi + UTC+3 saat hesap testi.
MF-08: UI/UX, Tasarım ve 4 Çözünürlük Değerlendirmesi
Alan	Detay
Finding ID	MF-08
Severity	Medium (P2)
Status	Confirmed (Kaynak kod + npx eslint src ile doğrulandı; canlı tarayıcı render/screenshot testi koşulmadı — yerel sunucu ayakta olmadığı için)
Affected files	src/components/musicflow/{analytics.tsx,production-center.tsx,playlist-import.tsx,studio.tsx,queue.tsx,overview.tsx}, worker/src/insights.ts:130
Evidence	- Ham teknik etiketler & yazım hataları: analytics.tsx Object.entries(item.data) ile category_mix, engagementRate, sampleSize gibi ham anahtarları basıyor; metric.status (not_collected) ham yazılıyor; "statistikleri", "Platform eriŞilebilirliği", overview.tsx "PaylaŞım", insights.ts:130 "AŞağıda/açılıŞ", queue.tsx "disponible" yazım hataları mevcut. playlist-import.tsx:718,721,750,753,756 JSX içinde template literal işaretlerini unuttuğu için kullanıcıya literal ${stats.selected} ve "${deleteConfirm.title}" basıyor + "parayı" yazım hatası var.
- Tema ve buton tutarsızlıkları: Dark tema (#090909) içinde playlist-import.tsx:768 bg-blue-50 ve studio.tsx:558 bg-emerald-50 açık renk kart basıyor; queue.tsx:407 var olmayan className="Btn" kullanıyor; studio.tsx:240 handleRender butona bağlı değil.
- Çözünürlük bazlı kod incelemesi:
• 390 × 844 (Mobil): production-center.tsx:205 ve playlist-import.tsx:646 tabloları overflow-hidden kapsayıcı içinde ve overflow-x-auto sarmalayıcısı olmadan tanımlı -> sütunlar (w-16, w-20) ezilir/kesilir.
• 768 px (Tablet): Sabit genişlikli tablo sütunları ve uzun başlıklar yan yana butonlarla sıkışır; yatay kaydırma veya kart dönüşümü yok.
• 1280 × 800 (Laptop): Ana düzen sığsa da çift kuyruk (items vs videoJobs) aynı sekmede bilişsel yük ve görsel karmaşa yaratır.
• 1920 × 1080 (Masaüstü): Genel görünüm işlevsel olmakla birlikte studio.tsx içinde pasif kalmış handleRender / r2Key akışları ve jenerik metrik kartları tutarlılık eksikliği gösterir.
• Tarayıcı testi durumu: Port 8080/8787 üzerinde aktif sunucu olmadığı için canlı viewport ekran görüntüsü alınmamıştır (doğrulama statik kod ve CSS incelemesidir).
Root cause	Bileşenler arası ortak durum etiketi, i18n/Türkçe sözlük, responsive tablo wrapper ve tema token disiplini uygulanmamış.
Impact	Mobil ve tabletlerde tablo metin kesilmesi, dark temada kontrast bozulmaları, bozuk ${...} metinleri ve kullanıcıya teknik/ham iç veri gösterimi.
Recommended fix	(1) overflow-x-auto + mobil kart görünümü ekleyin. (2) Ham JSON anahtarlarını ve metrik/durum kodlarını Türkçe kullanıcı dostu haritaya (labelMap) bağlayın; ${...} JSX hatalarını {...} yapın; açık arka planlı bg-*-50 sınıflarını dark token'lara dönüştürün; büyük Ş harf ve yazım hatalarını düzeltin. (3) Onarım aşamasında Playwright ile 4 çözünürlükte canlı görsel doğrulama yapın.
Regression risk	Düşük
Verification	Onarım sonrası npm run build + Playwright 390x844, 768x1024, 1280x800, 1920x1080 ekran görüntüsü ve yatay taşma (scrollWidth <= innerWidth) testi.
Ek Kritik Bulgular (MF-09 — MF-13)
ID	Önem	Özet & Kanıt	Etkilenen Dosyalar
MF-09	Critical (P0)	Canlı auto_publish_enabled = 1 & Üretim Yayın Güvenliği Çelişkisi: Önceki doküman (DEPLOY_20261204.md) 0 bildirmesine rağmen canlı D1 analytics_policies.auto_publish_enabled = 1. Sadece production-safety.ts env bayrakları cron publish'i durduruyor; UI/API PUT /api/analytics/policy açık kaldıkça bu değer tekrar 1 yazılabilir.	worker/src/analytics/policy-store.ts, worker/src/production-safety.ts, D1 analytics_policies
MF-10	High (P0)	Renderer Test Süiti Kırık & Root Lint Takılması: renderer/test/helpers/minimal-server.ts dosyası yalnızca \\] karakteri içerdiği için renderer npm run typecheck (exit 2) ve npm test (2 fail: minimal-renderer-contract, minimal-renderer-integration) kırılıyor. Root eslint.config.mjs ignores listesi "**/node_modules/**", "worker/.wrangler/**" içermediği için npm run lint asılı kalıyor; npx eslint src ise 3 error, 34 warning veriyor.	renderer/test/helpers/minimal-server.ts, eslint.config.mjs, src/components/musicflow/playlist-import.tsx:173, src/lib/musicflow/engine.ts:180, src/lib/musicflow/track-match.ts:182
MF-11	High (P1)	POST /api/video/jobs/:id/publish Claim Sızıntısı & Cron Eksik Metadata: worker/src/index.ts:1781-1785 publish başarısız/blok olduğunda releaseOpenJobClaim çağırmadan status='blocked' yapar -> video_open_job_claims sızıntısı. worker/src/analytics/production.ts:138-153 cron ile oluşturulan video işlerine match_status, verification_level, rights_status alanlarını NULL bırakır -> tüm cron işleri yeni onay kapısından geçemez.	worker/src/index.ts:1781-1785, worker/src/analytics/production.ts:138-153
MF-12	Medium (P2)	Stale renderer_instances + media-signing Anahtar Bağımlılığı + Bellek İçi Rate Limit: renderer-1794539001494 21 gündür stale olmasına rağmen status='online' görünüyor. media-signing.ts:25 ADMIN_TOKEN'dan anahtar türetiyor. rate-limit.ts Cloudflare edge isolate'ları arasında paylaşılmıyor ve pruneRateLimits hiç çağrılmıyor.	worker/src/index.ts:2053-2104, worker/src/media-signing.ts:25, worker/src/rate-limit.ts
MF-13	Medium (P2)	Çoklu useCloud().run() Yarışı & schema.sql / d1_migrations Kayması: production-center.tsx:64 ve queue.tsx:61,214,224 ardışık run() çağrıları paylaşımlı busy/msg state'inde yarışır. d1_migrations canlıda yalnızca 0001'i içerir (0002..0007 eksik kayıtlı) ve worker/schema.sql güncel şemayı yansıtmaz.	src/lib/musicflow/cloud-store.ts, worker/schema.sql, worker/migrations/0002..0007
10. Güvenlik ve Production Denetimi
Alan	Mevcut Durum	Tespit Edilen Risk	Öneri
auto_publish_enabled	Canlı D1'de 1; cron production-safety.ts env korumasıyla bloklu.	auto_publish_enabled=1 olması yanlış politika varsayımına yol açar; PUT /api/analytics/policy üzerinden manipüle edilebilir.	Onarım fazında (kullanıcı onayıyla) D1'de 0'a çekilmeli ve UI'da açık üretim kilidi göstergesi eklenmeli.
Production Activation Guard & Allowlist	Yalnızca Renderer'da (activation-guard.ts, uncommitted tek-job allowlist); Worker claim/next korumasız.	İstemci taraflı koruma tek başına yetmez; geçerli ADMIN_TOKEN'a sahip herhangi bir poller istenmeyen pending işleri çekebilir.	Worker claim/next içine sunucu taraflı allowlist/doğrulama şartı ekleyin.
Admin Authentication & Rate Limit	safeEqual ile sabit zamanlı Bearer token kontrolü doğru uygulanmış (worker/src/index.ts:285). Rate limit isolate içi Map.	Token tek başına hem UI hem Renderer hem R2 imzalama kök anahtarı olarak kullanılıyor; brute-force rate limit global değil.	Ayrı MEDIA_SIGNING_SECRET ve scope'lu renderer token veya Cloudflare Rate Limiting kuralı ekleyin.
Token & Secret Saklama	Platform tokenları ve app_credentials AES-GCM (ENCRYPTION_KEY) ile D1'de şifreli. Ancak renderer/.env ve XML dosyalarında dummy token var; Windows User env üzerinde 64 char gerçek token duruyor.	İki farklı token kaynağı sessiz uyumsuzluğa yol açıyor; yanlışlıkla dummy veya gerçek token'ın git'e düşme riski yönetilmeli.	.gitignore doğrulaması, tek güvenli env kaynağı ve startup token sağlık kontrolü (401 erken yakalama).
OAuth & CORS	/oauth/callback/:platform salt-okunur yönlendirme yapıp mutasyonu authenticated POST /api/oauth/:platform/complete ile yapar (iyi tasarım). CORS APP_ORIGIN + LOCAL_ORIGINS ile sınırlı; Origin olmayan isteklere açık (Renderer/curl için gerekli).	code ve state URL query string'de APP_ORIGIN'e taşınır (tarayıcı geçmişi/referer riski düşük ama loglara düşebilir).	Callback sonrası frontend URL query parametrelerini history.replaceState ile temizlemeyi doğrulayın.
Public R2 (/media/posters/...) vs Signed Stream	Posterler kimlik doğrulamasız public, videolar 30 gün geçerli HMAC token ile servis edilir.	posters/ path tahmin edilebilir (genre/file.png), videolar ise ADMIN_TOKEN rotasyonunda kırılır.	Ayrı imzalama anahtarı (MEDIA_SIGNING_SECRET) kullanın.
11. Test, Lint, Build & Antigravity Araç/Skill Altyapısı Denetimi
11.1 Çalıştırılan Doğrulama Sonuçları (Güncel Gözlem)
Kontrol	Komut	Sonuç	Detay
Root Typecheck	npm run typecheck	PASS (exit 0)	Temiz
Root Unit Tests	npm test	PASS (99/99, 18 suites, 0 fail, 3949ms)	production-test-guard.cjs aktif
Worker Typecheck	cd worker && npm run typecheck && npm run typecheck:test	PASS (exit 0)	Temiz
Worker Unit Tests	cd worker && npm test	PASS (292/292, 0 fail, 11316ms)	production-test-guard.cjs aktif
Renderer Typecheck	cd renderer && npm run typecheck	FAIL (exit 2)	test/helpers/minimal-server.ts(1,1..3): TS1127/TS1128 (\\])
Renderer Unit Tests	cd renderer && npm test	FAIL (112 pass / 2 fail, exit 1)	minimal-renderer-contract.test.ts & minimal-renderer-integration.test.ts SyntaxError: Expected unicode escape ile fail
Root Lint	npm run lint (eslint .)	HUNG / CANCELLED (>2m27s)	eslint.config.mjs alt klasörlerdeki node_modules/.wrangler dizinlerini ignore etmiyor
Src Lint (Hedefli)	npx eslint src	FAIL (exit 1, 13s)	3 errors, 34 warnings (playlist-import.tsx:173, engine.ts:180, track-match.ts:182 error + Hook/unused-var uyarıları)
Canlı E2E Browser QA	Playwright 1.62.0	NOT RUN	Port 8080/8787 üzerinde sunucu açık değil (e2e-studio.spec.ts çalıştırılmadı)
11.2 Antigravity Skills, Araçlar ve MCP Değerlendirmesi
Doğrudan Kullanılabilir Yetenekler:
web-design-guidelines & frontend-design: MF-08 UI/UX düzeltmeleri, token disiplini, erişilebilirlik ve 4 çözünürlük responsive iyileştirme fazında doğrudan yol gösterici olarak kullanıldı/kullanılacaktır.
review-team: Onarım sonrasında çok açılı (correctness, security, UX, testing) son kod incelemesi için uygundur.
playwright (1.62.0 kurulu): Onarım sonrası yerel dev/preview sunucusunda 390x844, 768x1024, 1280x800, 1920x1080 ekran doğrulaması için hazırdır.
Eksik / Kullanılamayan Entegrasyonlar: Kurulu plugin hesabı (list_plugin_accounts) ve aktif mcp_config.json bulunmamaktadır; harici servis denetimi yalnızca wrangler d1 ve R2 API üzerinden salt-okunur olarak yapılabilmiştir.
12. Önceliklendirilmiş Onarım Yol Haritası (P0 — P3)
Faz 1 — P0: Acil Güvenlik, Test Altyapısı ve Durdurucu Pipeline Hataları
Canlı Güvenlik Kilitleri (MF-09, MF-01):
Onay ile canlı D1'de analytics_policies.auto_publish_enabled = 0 ayarına çekin ve PUT /api/analytics/policy tarafında açık güvenlik doğrulaması ekleyin.
Worker POST /api/video/jobs/claim/next endpointine sunucu taraflı doğrulama/allowlist filtresi (rights_status='verified', match_status='verified', opsiyonel allowlist) ekleyin.
Test & Lint Altyapısını Yeşile Getirme (MF-10):
renderer/test/helpers/minimal-server.ts dosyasını geçerli test sunucusu koduyla onarıp Renderer typecheck + 114/114 testlerini yeşile çevirin.
eslint.config.mjs ignores listesini "**/node_modules/**", "**/dist/**", "**/.wrangler/**" ile düzeltin ve src/ içindeki 3 ESLint hatasını giderin.
YouTube / Audio 403 & Verification Deadlock Onarımı (MF-03):
worker/src/index.ts içinde verification_level üretimini (policy-store.ts ve publishing.ts sözleşmesiyle uyumlu hale getirerek) ve analytics/production.ts cron job metadata üretimini düzeltin.
renderer/src/poll.ts içinde resolveTrack fallback'ine providerTrackId + normalize başlık gönderin; source_type='youtube' işlerde klibi önce indirip ses kaynağını FFmpeg ile klipten ayıklayabilme / fallback yolunu kurun; geçici 403 hatasını ilk denemede kalıcı blocked yapmayın.
renderer/src/PosterComposition.tsx & PosterFrame.tsx içinde videoSrc mevcutken <Video muted> katmanının PosterFrame tarafından örtülmesini önleyin.
Windows Renderer Startup Tekilleştirme (MF-02):
scripts/startup.ps1, scripts/start-renderer.ps1, TaskScheduler_MusicFlowAI_Renderer_Updated.xml ve renderer/.env token/yol çakışmalarını giderin; tek-instance lock + kalıcı döner log ekleyin (çalışan çift poller sürecini kullanıcı onayıyla temizleyin).
Faz 2 — P1: Veri Bütünlüğü, Kuyruk/Silme, Poster ve Analytics Onarımı
Kuyruk Silme, Reddetme & R2 Temizliği (MF-05, MF-11):
DELETE /api/video/jobs/:id içine UPDATE renderer_instances SET current_job_id = NULL, R2 video silme ve düzeltilmiş published_tracks kontrolü ekleyin; publish hata çıkışında releaseOpenJobClaim çağırın.
queue.tsx silme/bloklama durum makinesini Worker ALLOWED kurallarıyla hizalayın; production-center.tsx "Reddet" butonunu rejectVideoJoba bağlayın.
R2'daki 3 yetim jobs/ nesnesini kullanıcı onayıyla temizleyin.
Poster Eşleştirme ve Studio Canvas (MF-04, MF-06):
track-match.ts songTitleMatches ve normalizeVideoTitle (Frontend + Worker ortak mantık) hatalarını giderin; manuel poster akışını katı video kimlik kuralından ayrıştırın.
poster.tsx içinde readyRef sıfırlama/repaint bug'ını ve cancelled korumasını düzeltin; start() animasyon döngüsünü çalıştırın; studio.tsx kullanılmayan handleRender akışını netleştirin (bağla veya kaldır).
Analytics Sync Lock, Oturum ve Metrik Eşleme (MF-07):
analytics_scheduler_locks takılı kilidini locked_until < now ve try/finally release ile onarın; POST ve GET /api/analytics/sync akışını analytics_sync_sessions tablosunda birleştirin.
analytics.tsx içindeki metric_name okuma ve "default" genre hatalarını düzeltin; dashboard.ts saat dilimini Europe/Istanbul yapın; IG collector metriklerini genişletip API kapsam sınırlarını UI'da açıkça açıklayın.
Faz 3 — P2: UI/UX, Mobil Uyumluluk, Şema & Güvenlik Sertleştirme
UI/UX ve 4 Çözünürlük Düzenlemeleri (MF-08, MF-13):
playlist-import.tsx ${...} JSX hatalarını, overview.tsx/analytics.tsx/queue.tsx/insights.ts yazım hatalarını, bg-*-50 dark tema çakışmalarını ve ham teknik etiketleri düzeltin.
production-center.tsx ve playlist-import.tsx tablolarını overflow-x-auto / mobil kart yapısına geçirin; useCloud().run() yarışını giderin.
Playwright ile 390×844, 768px, 1280×800, 1920×1080 ekran doğrulaması yapın.
D1 Şema / Migration Eşitleme ve Güvenlik Sertleştirme (MF-12, MF-13):
worker/schema.sql ile 0002..0007 migration geçmişini (d1_migrations) uyumlu hale getirin.
Stale renderer_instances heartbeat timeout temizliği, ayrı MEDIA_SIGNING_SECRET ve periyodik pruneRateLimits() ekleyin.
Faz 4 — P3: Teknik Borç ve İzleme
Kullanılmayan bileşen/import temizliği (catalog.tsx, analytics.tsx, turkish-rap.ts ESLint uyarıları) ve otomatik uçtan uca smoke test paketinin CI/yerel doğrulama akışına alınması.
