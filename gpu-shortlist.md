# GPU hosting shortlist for Kong (researched Sun Oct 25, 2026, CT). Research only, nothing bought.

## Headline
- Used RTX 3090 prices have risen to ~$1,500 (eBay sold median $1,522, 329 sales/14d, gpusold.com, updated 2026-10-24; compsniper.com median $1,504). That is OVER the $1,200 cap.
- Within $1,200, the only card with OK rental economics is a NEW RTX 5070 Ti 16GB (~$1,180 at Newegg marketplace). Payback is still ~2+ years (estimate). Rental hosting at this budget is a weak investment.

## Inputs (sources)
- Power: Dominion VA Schedule 1 all-in 15.99–17.92¢/kWh (Oct–May tier1 17.51¢), plus $7.58/mo fixed, taxes extra. https://rategrid.dev/rates/virginia-electric-power/dominion-va-schedule-1 ; tariff https://www.dominionenergy.com/-/media/content/rates-and-tariffs/pdfs/virginia/residential/schedule-1.pdf . Used 17.5¢.
- Vast renter medians Oct 25 2026: RTX 3090 $0.27/hr (69 listings), RTX 4090 $0.60, 5090 $0.85. https://codelace.com/gpu-prices
- Vast host keeps renter price ÷~1.33 (Vast markup on top). Host-rate defaults (Sep 14 2026): 3090 $0.12, 3090 Ti $0.14, 4070 Ti S $0.10, 4080S $0.14, 4090 $0.37, 5070 Ti $0.18, 5080 $0.25, A4000 $0.08, A5000 $0.15. https://vast.sale/sources?lang=en
- FastGPU: cheapest 3090 on Vast $0.12/hr -> ~$12/mo net at 50%. https://fastgpu.co/gpu-rental-yield/rtx-3090
- Salad (runs on Windows app): rates from Sep 12 2026, High tier: 3090 $0.102, 3090 Ti $0.114, 4070 Ti S $0.126, 4080 $0.138, 5070 Ti $0.135, 5080 $0.156, 4090 $0.198. https://blog.salad.com/earning-rate-changes-september-2026/ . Measured 4090 avg $0.202/hr incl idle (Oct 6–12). https://hustle-weekly.beehiiv.com/p/hustle-weekly-10-renting-out-your-gpu-an-rtx-3060-earns-2-9-cents-an-hour-about-what-100-w-of-power
- Card prices: 3090 used ~$1,500 (above); 4070 Ti Super used ~$811 (https://www.getpcparts.com/market-prices/gpu-graphics-cards/rtx-4070-ti-super); A4000 used $899 median (https://gpusold.com/gpu/rtx-a4000); 5070 Ti new $1,179.99–$1,389.99 (https://instockalert.io/us/dc/nvidia-rtx-5070-ti , https://www.nowinstock.net/computers/videocards/nvidia/rtx5070ti/full_history/); 5080 new from $1,699 (https://bestvaluegpu.com/history/new-and-used-rtx-5080-price-history-and-specs/); 4090 used ~$3,099 (1 sale, Oct 2, https://sillectus.com/media/budget-ai-server-build/ebay-sold-gpu-prices-2026-10-02.csv).

## Payback (ESTIMATES) — Vast, 60% utilization, 17.5¢/kWh, +80 W host-PC overhead 24/7 ($0.34/day)
| Card | Price | Host $/hr | Gross/day | GPU power/day | Net/day | Payback |
|---|---|---|---|---|---|---|
| RTX 5070 Ti 16GB (new) | $1,180 | $0.18 | $2.59 | $0.76 | $1.49 | ~26 mo |
| RTX 3090 24GB (used) | $1,500 | ~$0.20 (median/1.33) | $2.88 | $0.88 | $1.66 | ~30 mo |
| RTX 4090 24GB (used) | ~$3,000 | ~$0.45 | $6.48 | $1.13 | $5.01 | ~20 mo (over budget) |
| RTX 4070 Ti Super 16GB (used) | $811 | $0.10 | $1.44 | $0.72 | $0.38 | ~70 mo |
| RTX A4000 16GB (used) | $899 | $0.08 | $1.15 | $0.35 | $0.46 | ~64 mo |
Salad 3090 at High tier running 24/7: $2.45 gross − $1.47 power − $0.34 = ~$0.64/day. Utilization is unpublished on both platforms; 60% is an assumption. Excludes host PC cost, internet, taxes, resale value.

## Brands / models
- Prefer: ASUS TUF / Strix, MSI Gaming X Trio / Suprim, Gigabyte Gaming OC, Founders Edition; EVGA FTW3 (but EVGA left GPUs in 2022, warranty aging).
- 3090 (any brand): GDDR6X on the BACK of the PCB runs hot (often 100–110°C under memory-heavy AI load). Re-pad, add backplate fan, power-limit ~280 W. 3090 Ti fixed this (all memory on front) but draws 450 W.
- Avoid blower/"Turbo" and Dell/HP OEM 3090s for 24/7 in a home case (loud/hot), and "parts only" listings. 5070 Ti uses 12V-2x6 connector: seat fully.

## Listings seen (prices as shown, Oct 2026)
1. Gigabyte RTX 5070 Ti Eagle OC SFF 16G — $1,179.99, Newegg (in stock Oct 22) — https://www.newegg.com/p/pl?d=5070+ti
2. MSI RTX 5070 Ti 16G Shadow 3X OC — $1,169.99, MSI store (last seen in stock Aug 5) — https://instockalert.io/us/dc/nvidia-rtx-5070-ti
3. ASUS RTX 5070 Ti TUF Gaming OC — $1,389.99, Amazon (in stock Oct 25) — via https://instockalert.io/us/dc/nvidia-rtx-5070-ti
4. EVGA RTX 3090 XC3 Ultra, used, seller in Leesburg VA, 100% / 231 fb — $1,499 free ship, eBay — https://www.pricesift.app/used/nvidia-rtx-3090-24gb
5. MSI RTX 3090 Gaming X Trio, used, 100% / 43 fb — $1,500 free ship, eBay — same page.
(ASUS Strix 3090 at $1,433.99 there is a 1-feedback seller: avoid.)

## Host requirements
- Vast: Ubuntu Server 22.04/24.04, ≥2 physical CPU cores per GPU w/ AVX, RAM ≥ GPU VRAM, SSD with 200 GB for Docker, 500 Mbps up AND down for verification, public IPv4, forwarded ports, high uptime (downtime hurts reliability score). https://docs.vast.ai/host/verification-stages
- Salad: Windows app; recommends 32 GB RAM / 500 GB storage. https://www.reddit.com/r/SaladChefs/comments/1r3x068/does_salad_still_can_make_money/
- Host PC estimate if Kong has none: ~$400–700 used (6+ core CPU, 32 GB RAM, 1 TB SSD, 850 W PSU) — ESTIMATE, not priced live. Plus symmetric fiber (Fios) needed for Vast.
