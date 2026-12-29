[Türkçe](README.md)

# awesome-bist

[![links](https://github.com/onuryuksel17/awesome-bist/actions/workflows/links.yml/badge.svg)](https://github.com/onuryuksel17/awesome-bist/actions/workflows/links.yml)

A curated list of official data sources, libraries, tools and research for Borsa İstanbul (BIST) and Turkish financial data, with a focus on open source.

Missing a resource? [Contribute](#contributing) a one-line pull request in Turkish or English.

## Contents

- [Official data sources](#official-data-sources)
- [Python libraries](#python-libraries)
- [AI and MCP tools](#ai-and-mcp-tools)
- [Accounting and reporting standards](#accounting-and-reporting-standards)
- [Research and replication](#research-and-replication)

## Official data sources

- [Borsa İstanbul](https://www.borsaistanbul.com) - Daily bulletins, indices, trading and market data.
- [Hazine ve Maliye Bakanlığı](https://www.hmb.gov.tr) - Public finance and debt statistics.
- [KAP - Kamuyu Aydınlatma Platformu](https://www.kap.org.tr) - Company disclosures, financial statements and annual reports.
- [KGK - Kamu Gözetimi Kurumu](https://www.kgk.gov.tr) - Turkish accounting and financial reporting standards (TMS/TFRS) and implementation notices.
- [SPK - Sermaye Piyasası Kurulu](https://www.spk.gov.tr) - Regulations, bulletins, prospectuses and capital market statistics.
- [TCMB EVDS](https://evds2.tcmb.gov.tr) - The central bank’s electronic data service for interest rates, exchange rates, inflation, money and balance of payments series.
- [TEFAS](https://www.tefas.gov.tr) - Daily prices and portfolio data for investment and pension funds.
- [TÜİK Veri Portalı](https://data.tuik.gov.tr) - Consumer and producer price indices, growth, employment and other official statistics.

## Python libraries

- [bistpanel](https://github.com/onuryuksel17/bistpanel) - A company panel built from Borsa İstanbul bulletins and KAP financial statements. It includes delisted companies to avoid survivorship bias.
- [borsapy](https://github.com/saidsurucu/borsapy) - A yfinance-style API for BIST equities, foreign exchange, crypto, funds and inflation data.
- [evds](https://github.com/fatihmete/evds) - Python access to TCMB EVDS data.
- [evdspy](https://github.com/SermetPekin/evdspy-repo) - A lightweight Python SDK and Streamlit interface for EVDS.
- [isyatirimhisse](https://github.com/urazakgul/isyatirimhisse) - Retrieves share data from the İş Yatırım website.
- [pykap](https://github.com/cemsinano/pykap) - A Python wrapper for KAP data.
- [tefas-crawler](https://github.com/burakyilmaz321/tefas-crawler) - Retrieves publicly available fund data from TEFAS.
- [tms29](https://github.com/onuryuksel17/tms29) - Uses the consumer price index to restate Turkish lira series in the purchasing power of a chosen period under TMS 29 (IAS 29).
- [yfinance](https://github.com/ranaroussi/yfinance) - Yahoo Finance data. Append `.IS` to BIST tickers, for example `THYAO.IS`.

## AI and MCP tools

- [borsa-mcp](https://github.com/saidsurucu/borsa-mcp) - An MCP server for Borsa İstanbul, US stock markets and fund data.

## Accounting and reporting standards

- [KGK TMS/TFRS](https://www.kgk.gov.tr) - Official texts of the Turkish Accounting Standards and Turkish Financial Reporting Standards.
- [tms29](https://github.com/onuryuksel17/tms29) - An open-source Python implementation of TMS 29 adjustments for hyperinflation.

## Research and replication

- [bist-temettu-testi](https://github.com/onuryuksel17/bist-temettu-testi) - A point-in-time backtest of dividend portfolios formed during the 2014 and 2018 crises. How much of the initial investment did dividends recover in real terms?
- [qmj-bist](https://github.com/onuryuksel17/qmj-bist) - Code and aggregate results for a Borsa İstanbul replication of the *Quality Minus Junk* factor (Asness, Frazzini & Pedersen, 2019).

## Contributing

1. **One resource per pull request.** Use `- [Name](link) - Short description.`
2. **Sort alphabetically within each section.** If no section fits, suggest a new one in your pull request.
3. **Check that the link works and the resource is current.** Code repositories must have been updated in the last 12 months.
4. **Prefer free and open-source resources.** Mark paid resources with `(ücretli)` in the description.
5. **No advertising.** Choose lasting reference material over personal blogs and course sales pages.
6. **Update both files** when adding a resource, keeping the links in [README.md](README.md) and README.en.md in sync.

Links are checked automatically on each pull request and weekly.

To contribute code, see [bistpanel](https://github.com/onuryuksel17/bistpanel) and its [good first issues](https://github.com/onuryuksel17/bistpanel/labels/good%20first%20issue).

## Licence

[CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) — This list is in the public domain.
