Some background materials:

[Summary ppt](https://geoscienceau-my.sharepoint.com/personal/sudipta_basak_ga_gov_au/Documents/Alexei/location_iloc_papers/3_location.pdf)

[Three-dimensional empirical traveltimes: construction and application](https://academic.oup.com/gji/article/156/2/307/598301)

[High-precision relocation of long-period events beneath the
summit region of K¯ılauea Volcano, Hawai‘i, from 1986 to 2009](http://onlinelibrary.wiley.com/doi/10.1002/2014GL059819/full)

[Revision of earthquake hypocentre locations in global bulletin
data sets using source-specific station terms](https://watermark.silverchair.com/ggw405.pdf?token=AQECAHi208BE49Ooan9kkhW_Ercy7Dm3ZL_9Cf3qfKAc485ysgAAAbcwggGzBgkqhkiG9w0BBwagggGkMIIBoAIBADCCAZkGCSqGSIb3DQEHATAeBglghkgBZQMEAS4wEQQM6red5uOKojstTmdIAgEQgIIBar8Q1AN8NxcTDb_cf_3wbfFXcblvoEvMFCme0dUZ6TBjvEb4vP8TmNdHEFa3Y_bPnPfZberh6yNWbjv3LFrAEPjPf2FYtmWxEgzaseL9Ccy7gDBbAjwsAJ2J8mVzI29JcbkjqqIKc58h3bBqshZq3zkxLDUDlP1UlvfV-DYAHmT6r4dVc_pDznY-Abo6YST7Fbe_9uiI5fMoCUqZ55uapYiNcHnfsNx8Kvm919FPIyOX5bpYac7Kbbr3jW9nVGL0_i2ahKHSB7CF1M8rqgUK-vBcreG_6AUwL176yLzWkgrtytA3B9Ph91iOcwx0o3SJ6ZyL5-9pMzi1KzO2Q50A2_A2rPhbjt9L_SJc0L5mKa46G_U5f1X7iUFxpWtAz2gZDtEr6iavXz2rixwP769iNwtavfJZue0kDIh2fq5uUgjRQVkGIs_szs6Dojkq3VJtj0LLY0sDjOszeyTuaSckK6Wa2p_x0yjbPSpU)

[Useful tutorial](http://geophysics.eas.gatech.edu/people/zpeng/Teaching/EAS8803_S08/ttime/)


[Fortran code here may be useful.](https://github.com/ThomasLecocq/comploc)

Steps:
1. Use `iloc` on all events and record the residuals.
1. Calculate mean/median `ssst` for each grid and each station and interpolate the residuals for the whole country.
1. Use `iloc` for each event and go back to 1. Repeat this cycle a few times.
1. Optionally do a `static station terms calculation` (at which step?)

We are to either use a `thin plate spline interpolation with generalized cross validation` or `3D kriging` to interpolate the travel time residuals.

Defn of Travel Time Residual: observed travel time - theoretical travel time.