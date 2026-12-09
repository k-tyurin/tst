# ciper-summary

Сводка по криптографии и ECDSA P-256. Состояние на 9–10 декабря 2026.

## TL;DR

P-256 официально никто не «сломал», технических деталей атаки не опубликовано.
Но за неделю с 1 декабря 2026 индустрия уже начала от него отказываться — и это
главное практическое следствие. Chrome и Edge перестают доверять P-256 CA-ключам
с 15 марта 2027.

## Хронология

- **1–2 декабря 2026** — NSA выпустила advisory «Immediate Actions to Push Toward
  Post-Quantum»: немедленно ускорять переход на PQC, классический fallback — P-384
  и сильнее. Алгоритм, который затронут, не назван.
- **3 декабря 2026** — Bruce Schneier написал, что источник сообщил ему: «P-256
  сломан». NIST выпустил заявление: в своих PQC-стандартах уверены, но
  пересматривают сроки деприкации квантово-уязвимых алгоритмов и выпустят более
  агрессивный timeline.
- **5 декабря 2026** — OpenAI и Anthropic официально подтвердили: при тестировании
  непубличных моделей независимо нашли слабости в математике (не в реализациях)
  части криптографии, защищающей интернет. Доложили правительству США, методы не
  публикуют, свои миграции сдвинули на первую половину 2027. Подчёркивают:
  PQC-стандарты не затронуты, немедленной угрозы публике нет.
- **8–9 декабря 2026** — NYT и профильные издания сообщили, что речь конкретно об
  elliptic curve cryptography. Anthropic при этом запретил использовать Claude для
  исследований взломов широко применяемой криптографии, а NSA обсуждает
  ограничения на AI-исследования в криптографии.

## Что это значит по существу

P-256 даёт ~128 бит стойкости. Никто публично не показал практическую атаку,
восстановление ключа или стоимость такого восстановления. Консенсус осторожный:
«найден путь», демонстрация ожидается через 6+ месяцев, планировать стоит на то,
что хорошо финансируемое государство сможет подделать подпись на 256-битном
ECC-ключе к середине 2027.

Curve25519/Ed25519 под тем же подозрением (это тот же ECDLP). RSA-2048 тоже в
списке «слабых» у Mozilla.

## Объявленные сроки

| Кто | Что делает | Когда |
|---|---|---|
| Google Chrome | Не доверяет ECDSA P-256 ключам root/intermediate CA по умолчанию | 15 марта 2027 |
| Microsoft Edge / Windows | То же в Edge; удаление P-256 root-сертификатов из Trusted Root Program | февраль–март 2027 |
| Mozilla Firefox | Начинает предпочитать P-384 вместо P-256 | объявлено 3 дек 2026 |
| NIST | Пересмотр сроков деприкации квантово-уязвимых алгоритмов | скоро, «более агрессивно» |
| Cloudflare | Дедлайн полного PQ-перехода сдвинут с 2029 | конец 2027 |
| OpenAI / Anthropic | Миграция собственных систем | 1-е полугодие 2027 |

## Что делать практически

- Проверить алгоритм **intermediate CA** в своих TLS-цепочках, а не только leaf:
  ~27% промежуточных CA ещё на P-256, и именно они ломают доверие.
- Leaf-сертификаты на P-256 под RSA-цепочкой (например, GTS WR1) остаются
  валидными — паниковать не нужно.
- Если хостинг на Cloudflare — они сами переведут на P-384/P-521, ручных действий
  не требуется.
- Инвентаризировать остальное, где P-256/ES256: passkeys/WebAuthn, JWT-подписи,
  code signing, SSH (ecdsa-sha2-nistp256), mTLS между сервисами, VPN/IKE.
- Классический fallback — P-384 / RSA-3072+, целевое — гибрид с ML-KEM/ML-DSA.
  Ed25519 не является безопасным убежищем.

## Источники

- NSA advisory: https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/
- Заявление OpenAI и Anthropic: https://openai.com/index/joint-statement-recent-advances-cryptography/
- NIST: https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security
- SecurityWeek: https://www.securityweek.com/openai-anthropic-confirm-cryptographic-flaws-as-browsers-move-away-from-p-256/
- Bitsight (техразбор): https://www.bitsight.com/blog/is-nist-p-256-elliptic-curve-broken
- Разбор «что слышно и что делать»: https://postquantum.com/post-quantum/is-p256-broken/
- Chrome: https://blog.google/security/keeping-https-connections-safe-in-chrome/
- Mozilla: https://blog.mozilla.org/en/mozilla/post-quantum-transition/
