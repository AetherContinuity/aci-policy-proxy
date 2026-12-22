# aci-policy-proxy

Cloudflare Worker proxy for Finnish central-government open APIs.
Same pattern as `aci-fingrid-proxy` and `aci-pxweb-proxy`: these hosts are
not reachable from sandboxed tooling, and two of them need request shapes
(POST with JSON body, XML responses) that plain fetch helpers handle badly.

## Upstreams

| Source | Base | Data class |
|---|---|---|
| Valtioneuvoston Hankeikkuna | `api.hankeikkuna.fi/api/v2` | self-reported process data |
| Eduskunta | `api.eduskunta.fi/api/v1` | events — dates authoritative |
| Finlex | `opendata.finlex.fi/finlex/avoindata/v1` | authoritative |
| Kuopion kaupunki, Dynasty | `kuopio.oncloudos.com/cgi/DREQUEST.PHP` | events — meeting dates and minutes authoritative; agendas are proposals |

**Read this before using the data.** Hankeikkuna milestones and schedules
are what a ministry reports about its own work, not measurements. Cross-check
them against Eduskunta sitting/committee dates and Finlex statute numbers,
which are events and law respectively.

## Routes

    GET  ?hi=asettajat
    GET  ?hi=kohteet/uuid/<uuid>
    POST ?hi=kohteet/haku          body forwarded verbatim
    GET  ?hi_since=2026-08-01T00:00:00&tyyppi=LAINSAADANTO
    GET  ?series=HI-LAIT           live legislative projects
    GET  ?asia=VNS 8/2025          processing timeline + reports + opinions
    GET  ?edk_search=<json>        raw Eduskunta search query — see below
    GET  ?fx=akn/fi/act/statute/2024/123/fin@     Akoma Ntoso XML
    GET  ?fx=akn/fi/act/statute/list?format=json&limit=10&startYear=2026&page=2
    GET  ?votes=HE 51/2026                        täysistuntoäänestykset
    GET  ?edkpath=kansanedustajat/1297            one MP's record (passthrough)
    GET  ?dyn=meeting_handlers                    Kuopio: organs + latest meeting (HTML)
    GET  ?dyn=meeting&dynid=2026808               Kuopio: one meeting (HTML)
    GET  ?dyn=meetingitem&dynid=2026737-6         Kuopio: one agenda item, text and decision (HTML)
    GET  ?dyn=rss/meetingitems&show=100           Kuopio: newest agenda items (feed)

No args returns the route index.

### `?dyn=` — Kuopio Dynasty (added 2026-12-07)

Passthrough to the City of Kuopio meeting system for ACI TIKKA's local
observation. Host is fixed; `dyn` must be one of `meeting_handlers`,
`meetings`, `meeting`, `meetingitem`, `rss/meetingitems`, `rss/meetings`;
`dynid` is numeric or, for meetings from Dec 2026 on, a meeting GUID such as `8F5E5BFBX4452X4D4AX94EDX65BB570A9960` (`meetingitem`: `<meeting>-<item>`, e.g. `2026737-6`)
and `show` numeric. `meetings` and `meeting` require `dynid` (Dynasty's
own `id`, renamed so it cannot collide with other routes). Body is returned
unchanged with `X-Upstream` and `X-Upstream-Status`; parsing is the caller's
job. Cached 15 min. Reason: the Claude workspace cannot reach
`kuopio.oncloudos.com` (CONNECT 403), so TIKKA's parsers could not be tested
against the real page. An Esityslista becomes a Pöytäkirja when minutes are
published — the link text, not the URL, carries that distinction.

### `?edkpath=` takes the path raw — do not URL-encode slashes

The passthrough forwards the path exactly as written (see `worker.js`,
EDUSKUNTA-PASSTHROUGH). `?edkpath=kansanedustajat/1297` works;
`curl --data-urlencode "edkpath=kansanedustajat/1297"` sends `%2F` and
upstream answers 404. Only the *contents* of a single path segment are
encoded (`taysistunnot/asian-aanestykset/VNT%201%2F2026%20vp`). Verified
2026-11-20 after a mis-encoded test was briefly mistaken for a proxy bug.

### MP records: `kansanedustajat/<henkilonro>` (verified 2026-11-20)

- **No list endpoint.** `kansanedustajat` and `kansanedustajat/` return 404;
  `kansanedustajat/<word>` returns 400 (`should follow pattern ^\d+$`).
  Records are fetched one `henkilonro` at a time, and the number space has
  gaps (e.g. 900 → 404). A full roster needs the ids from another source
  (e.g. `?votes=` per-MP records) rather than blind enumeration.
- Fields include `ammatti`, `koulutukset`, `tyoura`, `edustajatoimet`,
  `valtioneuvostonJasenyydet`, `toimielinjasenyydet`, `eduskuntaryhmat`,
  `vaalipiirit`.
- **`tyoura` is self-reported and often empty.** Sampled: 300 → 2 entries,
  600 → 5, 1400 → 10, but 1100, 1297 and 1500 → 0. An empty `tyoura` means
  "not reported", not "no work history". Any analysis of MPs' pre-politics
  careers must treat it as missing data and report coverage, or it will
  silently overstate party-track careers.

## kohteet/haku body fields

`tyyppi` HANKE | LAINSAADANTO | TOIMIELIN | STRATEGIA ·
`tila` SUUNNITTEILLA | KAYNNISSA | PAATTYNYT ·
`valmisteluvaihe` ESIVALMISTELU | PERUSVALMISTELU | LAUSUNTOMENETTELY |
JATKOVALMISTELU | VALTIONEUVOSTON_PAATOKSENTEKO | EDUSKUNTAKASITTELY |
LAIN_VAHVISTAMINEN | KESKEYTETTY | VALMISTUNUT ·
`lainsaadantoTehtavaluokka`, `etappiTyyppi`, `toimielinTyyppi`,
`strategiaTyyppi` — see spec ·
`tunnus` e.g. `VNK:500:2014` · `asiasanat` YSO/JUHO URIs · `teksti` (string) ·
`asettamisPaivaAlku/Loppu`, `muokattuPaivaAlku/Loppu`,
`etappiAlkamisPaivaAlku/Loppu` as `YYYY-MM-DDTHH:MM:SS` — **no Z**.

Paging is **cursor-based**: `size` (1..10000) plus `searchAfter`. Not pages.
`HI-LAIT` and `HI-KAYNNISSA` used to hard-cap at `size:500` with no way to
see past it — they now page automatically up to the API's 10000 max per
page, looping further with `sort`-based `searchAfter` if a category ever
exceeds that. **The multi-page branch is unverified** — nothing tested
against this API has needed a second page yet, so if `?series=HI-KAYNNISSA`
ever looks truncated again, check whether the cursor field is really `sort`
before trusting the result.

## kohteet/haku response shape (LAINSAADANTO)

Each hit is `{ kohde, lainsaadanto, etapit, asiakirjat, asiasanat, linkit, ... }`.
`tunnus`, `nimi`, and `valmisteluvaihe` live inside `kohde`, not at the top
level — parse for `kohde.valmisteluvaihe`, not `.valmisteluvaihe`.

`lainsaadanto.heTiedot` carries tehtäväluokka, säädöstyypit, arvioitu
sivumäärä, kiireellisyys, and `perustuslakivaliokunnanLausuntoVaaditaan`.
`säädöstyyppi` includes `MUU_EU_POLITIIKKAAN_LIITTYVA` — EU origin is
machine-readable per statute. `linkit` carries EUR-Lex URLs where relevant.
`asiakirjat` (lausunnot etc.) can be large — 1,667 entries across 33
EDUSKUNTAKASITTELY-stage LAINSAADANTO hits in one test run.

## Known traps

1. **Base is `/api/v2`.** The official testausohje PDF documents `/api/v1`,
   which 404s with `No static resource`. The live OpenAPI 3.1 spec at
   <https://api.hankeikkuna.fi/api/api-docs> is authoritative; the PDF is not.
2. `hallitusohjelmat/karkihankkeet|painopistealueet|toimenpiteet` are the
   Sipilä-era model and still served. The current model is
   `hallitusohjelmat/rakenneElementit/haku` (POST) plus
   `rakenneElementtiTyypit` and `valitavoiteTyypit`.
3. `valmisteluvaihe` is the useful field for pipeline work: it exposes the
   whole chain esivalmistelu → lausuntomenettely → eduskuntakäsittely →
   lain vahvistaminen as a machine-readable enum.
4. **Response fields are nested, not flat.** See "kohteet/haku response
   shape" above — a parser expecting `.tunnus` or `.valmisteluvaihe` at the
   root gets `undefined` silently. Same trap shape as PxWeb's `category.index`.
5. **No HE-tunnus on the kohde while EDUSKUNTAKASITTELY, and the join to
   Eduskunta is still open.** None of the 33 EDUSKUNTAKASITTELY-stage
   LAINSAADANTO hits carry an Eduskunta HE-number, so `?asia=HE x/2026`
   can't be built directly off `kohteet/haku` results at that stage.
   `kohde.asianumerot` is a structured VN-diaarinumero (e.g.
   `VN/30707/2025`), present on every hit tested, stable for the case's
   lifecycle, and a solid anchor **within** Hankeikkuna — but confirmed not
   to carry over to Eduskunta's `search` API under any tried property (see
   trap 7). Two paths left, neither tried yet: check whether
   `lainsaadanto.heTiedot` on **later**-stage kohteet (LAIN_VAHVISTAMINEN,
   VALMISTUNUT — the HE has been annettu by then) carries an HE-number,
   which is cheap to check and immediately says whether the field is ever
   populated at all; or a VaskiData-style document table might carry the
   VN-number in its metadata (see trap 6 on where that table actually
   lives, still unconfirmed).
6. **`api.eduskunta.fi/api/v1` has no table API.** `?edk=` used to proxy
   `/tables/{Table}/rows`, but every table path 404s, and the host root
   returns an S3 `AccessDenied` — there's no table endpoint at this base at
   all. Removed rather than left advertising a broken route.
   `avoindata.eduskunta.fi` is the likely real host for that data; not
   confirmed, not wired up. `/search` (used by `?asia=`) is the only
   Eduskunta route confirmed working here.
7. **`/search` is scored, not filtered — `?asia=` used to trust it blindly.**
   A *valid* property always returns results, ranked by relevance to the
   whole corpus, even when the match value doesn't exist: a fake tunnus
   `HE 999/2099` scored **21,156** hits; a different fake, `ZZ 999/1900`,
   scored 67, top hit `RA 1900/1990` — unrelated to what was asked for.
   `maxResults:1` alone silently returns that top-scored guess as if it
   were the answer — same failure shape as `aci-fingrid-proxy`'s
   `startTime` returning live data instead of the requested window.
   `fetchAsia()` now checks the returned `eduskuntatunnus.fi` starts with
   the requested tunnus before returning it, throwing "not found"
   otherwise. An **unknown** property name is the one thing that reliably
   returns 0 hits — that's what makes trap 5's `edk_search` testing valid:
   0 hits there means "property doesn't exist", not "no match for this
   value". Any future use of `/search` (this route, `edk_search`, or code
   added later) needs to validate the specific field it asked about,
   never trust `results[0]`.

## Testing the Eduskunta join (`edk_search`)

`?edk_search=<json>` forwards the query object straight to Eduskunta's
`/search` endpoint — the same shape `fetchAsia()` uses internally, but with
the `category`/`property`/`match` left to the caller. It exists to close
trap 5: find whatever `search` property (if any) accepts Hankeikkuna's
`kohde.asianumerot` VN-diaarinumero. Read trap 7 first — `/search` is
scored, not filtered, and 0 hits is the only signal this route can safely
lean on (it means the property doesn't exist in the schema).

    GET ?edk_search={"category":"valtiopaivaasia","maxResults":5,"startFromIndex":0,"expression":{"and":[{"property":"diaarinumero","match":"VN/30707/2025"}]}}

Confirmed: `eduskuntatunnus` exists (scored, not filtered — see trap 7);
`teksti` exists but isn't free-text match. **Ruled out** (0 hits = property
doesn't exist on `valtiopaivaasia`): `diaarinumero`, `vnDiaarinumero`,
`hankenumero`, `asianumero`, `vnAsianumero`, `valtioneuvostonAsianumero`,
`tunnus`. None of these seven carry the VN-diaarinumero — the join isn't
findable this way. What's left: the `heTiedot`-on-later-stage-kohteet check
and the VaskiData path from trap 5, neither yet tried.

## Etappi cross-check: jumissa vs. kirjanpitovelka

An overdue `etapit` entry (`saavutettu: false`, past `etappiLoppu`) is
**not by itself** a stalled project — most of the time it's just a stage
nobody flagged done after the project moved on. The two cases are only
distinguishable by ordinal position, using the order `tyypit/kohteenValmisteluvaiheet`
returns:

- **Jumissa (stalled):** the overdue etappi's `valmisteluvaihe` **equals**
  the kohde's current `valmisteluvaihe`. The project hasn't moved past the
  stage it's late on.
- **Kirjanpitovelka (bookkeeping lag):** the kohde's current
  `valmisteluvaihe` is **ahead of** the overdue etappi's stage. It's stale
  data, not a stuck project.

Measured on the 33 EDUSKUNTAKASITTELY-stage LAINSAADANTO hits (one test
run): 2 jumissa, 10 kirjanpitovelkaa, 21 with no overdue etappi. Without
this ordinal check every one of the 12 overdue cases looks like an alarm;
with it, only 2 are.

Fetched values are re-queryable and do not belong in memory; this interface does.

## HTTP status and caching (2026-09-29)

Errors used to come back as 502 regardless of cause, so callers had to
search the message text for "404". Now:

| Case | HTTP | Body |
|---|---|---|
| Finlex statute does not exist | 404 | `{error, upstream_status: 404}` |
| `?votes=` has no record | 404 | same — **not** "no vote held": passed without a vote, still in progress and unknown tunnus all look alike |
| Upstream rate limit | 429 | back off, do not retry |
| Anything else | 502 | as before |

Error message texts are unchanged, so older callers that read the text
keep working.

Cache (Cloudflare Cache API, 200 responses only, header `X-Cache: HIT|MISS`):

| Route | TTL | Why |
|---|---|---|
| `?fx=akn/fi/act/statute/<y>/<n>/…` | 30 d | a published statute does not change |
| `?fx=…/list…` | 1 h | new numbers appear daily |
| `?votes=` | 6 h | a bill under consideration can get new votes |

A missing statute is never cached — the next number appears tomorrow.

## Finlex notes

- `list` returns at most 10 rows per page (`limit must be less than or equal to 10`).
  OGAS3 therefore walks statute numbers instead of paging the list.
- `FRBRdate name="dateIssued"` = vahvistuspäivä, `datePublished` = julkaisu säädöskokoelmassa.
- `FRBRauthor` is `organization_fi.parliament` even for ministry decrees — do not use it.
  Statute kind is in `finlex:typeStatute` (act, decree, decision, announcement).
- HE, committee report and EV are in `hcontainer name="preliminaryWork"`. Read HE numbers
  only from there: an HE mention in the body text can refer to another act's preparatory work.
