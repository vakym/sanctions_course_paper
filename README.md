# sanctions_course_paper

Сырые данные по санкциям в отношении России за период **2014–2026**. Юрисдикции: **США, Евросоюз, Великобритания**. Где возможно, собраны не только текущие срезы, но и **исторические версии** (на даты ключевых изменений).

## Структура и источники

### США — `sanction_data/usa/`

| Данные | Путь | Источник | Юридический смысл | Актуальность |
|---|---|---|---|---|
| SDN-список (advanced XML) | `sdn_advanced.xml` / `.zip` | OFAC, sanctionslist.ofac.treas.gov | Specially Designated Nationals — блокирующие санкции (заморозка активов) | 07.12.2026 |
| Non-SDN список | `cons_advanced.xml` | OFAC | Секторальные санкции (SSI по EO 13662) и прочие non-SDN списки | 04.11.2026 |
| Схема XML | `advanced_xml.xsd` | OFAC | Схема формата выгрузки | — |
| Годовые добавления SDN | `sdnew14…26.pdf` | OFAC | Новые назначения в SDN по годам | 2014–2026 |
| Годовые добавления SSI | `ssinew14…26.pdf` (нет №19) | OFAC | Новые записи в SSI по годам | 2014–2026 |
| Исполнительные указы | `executive_orders/` | govinfo.gov (Federal Register) | Правовое основание санкций (EO 13660–14114) | 2014–2023 |
| Директивы SSI №1–4 | `directives/` | OFAC | Секторальные ограничения (сроки долга, отраслевые запреты) | 2017 |
| Общие лицензии | `general_licenses/` | OFAC | Исключения и разрешения (GL 11, 18–26A, 135) | — |
| Статуты | `statutes/` | congress.gov / OFAC | CAATSA, Ukraine Freedom Support Act, IEEPA, NEA | — |
| Регламенты CFR | `cfr/` | ecfr.gov | 31 CFR §589, §587, 15 CFR §744 (Entity List + MEU List) | 07.12.2026 |
| Секторальные определения | `sector_determinations/` | OFAC | Определения секторов (финансы, оборона) для SSI | 2014 |
| Исторические срезы SDN | `historical_sdn/` | Wayback (treasury.gov) | Полные срезы SDN на даты | 2014–2024 |

### Евросоюз — `sanction_data/euro/`

| Данные | Путь | Источник | Юридический смысл | Актуальность |
|---|---|---|---|---|
| Регламент 269/2014 (консолид.) | `269/` (82 версии) | EUR-Lex (CELEX) | Заморозка активов за подрыв территориальной целостности Украины | 03/2014–11/2026 |
| Регламент 833/2014 (консолид.) | `833/` (35 версий) | EUR-Lex | Секторальные санкции против России | 09/2014–07/2026 |
| Decision 2014/145/CFSP (консолид.) | `cfsp_145/` (79 версий) | EUR-Lex | CFSP-решение о заморозке активов (первичный акт) | 03/2014–2026 |
| Decision 2014/512/CFSP (консолид.) | `cfsp_512/` (53 версии) | EUR-Lex | CFSP-решение о секторальных мерах | 08/2014–2026 |
| Исходные OJ-акты | `original_acts/` | EUR-Lex | Оригинальные тексты 269/833 и Decision 145/512 | 2014 |
| Смежные режимы | `other_regimes/` | EUR-Lex | Крым (692/2014), Беларусь (765/2006), ДНР/ЛНР (2022/263), права человека (2020/1998) | — |
| FSF — сводный список | `20261207-FULL-1_1(xsd) (1).xml` / `.zip` | data.europa.eu | Консолидированный санкционный список ЕС | 07.12.2026 |

### Великобритания — `sanction_data/uk/`

| Данные | Путь | Источник | Юридический смысл | Актуальность |
|---|---|---|---|---|
| UK Sanctions List | `UK-Sanctions-List.xml` / `.zip` | FCDO (geo-блок, через Wayback) | Сводный санкционный список Великобритании | 09.12.2026 |
| Уведомления FCDO | `Sanctions_Notices_Russia_FCDO_2026/` (45 шт.) | gov.uk | Уведомления об изменениях списка | 02–12/2026 |
| Уведомления OFSI | `HM_Treasury_Notices_Russia_OFSI_2022-2026/` (132 шт.) | gov.uk | Уведомления об изменениях списка | 10/2022–01/2026 |
| Уведомления OFSI (до 2022) | `ofsi_notices_pre2022/` (4 шт.) | Wayback | Уведомления 2014–2015 (частично) | 2014–2015 |
| Исторические срезы ConList | `historical_conlist/` (6 шт.) | Wayback (ofsistorage) | Срезы OFSI Consolidated List | 2022–2025 |
| SI 2019/855 | `legislation/SI_2019_855.xml.zip` | legislation.gov.uk | Russia (Sanctions) (EU Exit) Regulations | — |
| SAMLA 2018 | `legislation/SAMLA_2018.xml.zip` | legislation.gov.uk | Sanctions and Anti-Money Laundering Act 2018 | — |

## Как обновлять

- **США:** OFAC `https://sanctionslist.ofac.treas.gov` (SDN/non-SDN), eCFR `https://www.ecfr.gov`, Executive Orders через `https://www.govinfo.gov/link/fr/{vol}/{page}?link-type=pdf`.
- **ЕС:** EUR-Lex по CELEX — `https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:<номер>` (для консолидированных версий префикс `0`, список версий — на странице документа). Сайт закрыт AWS WAF, нужен браузер/куки.
- **Великобритания:** gov.uk (уведомления), legislation.gov.uk (нормативка), FCDO/OFSI-списки — только через Wayback (geo-блок/закрыт доступ).

## Примечания

- Крупные XML/HTML лежат в `.zip`; `.xml`-файлы рядом — это указатели Git LFS.
- Файлы нормативных актов в HTML скачаны с EUR-Lex и начинаются с `<!-- CONVEX # converter_version:... -->` (это признак полного документа).
- Для секрет-сканирования GitHub: некоторые идентификаторы законодательства (вид `key-<hex>`) — не секреты, а служебные `EffectId` из legislation.gov.uk; поэтому файлы законодательства хранятся в `.zip`.
