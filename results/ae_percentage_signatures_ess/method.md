# eSS attribution across SBS reconstruction thresholds

The inputs are the 67 SBS profiles in Supp. Table 5a, the 49 experimental profiles in Suppl_Table_3, and the per-tumour SBS activities in Supp. Table 4a. The preceding SBS-to-eSS reconstruction supplies the eSS mixture and reported cosine for each SBS.

At each threshold from 0 to 1 in increments of 0.01, remove SBS reference profiles whose reported reconstruction cosine is at least the threshold. Add the union of the eSS components in their reported mixtures. Fit each of the 67 original SBS profiles to this hybrid reference with SigProfilerAssignment 1.1.4 stagewise NNLS, using an add penalty of 0.10, a remove penalty of 0.01, and connected signatures disabled. Each normalized profile is scaled to 100,000 hypothetical counts for the fit so integer activity rounding operates at a fine scale. Identical reference panels share a fit. When SciPy NNLS reaches its iteration limit, use the bounded-variable least-squares solver with the same nonnegativity constraint for that call. The cutoff uses the reported two-decimal cosines.

Multiply each tumour’s published SBS activity vector by the fitted eSS fraction of each original SBS profile. The resulting eSS activity estimates use the compendium’s profile-fit-then-attribution approach with the 16-cancer study’s available profiles and activities. Per-tumour observed SBS96 mutation counts would be needed for a direct tumour-catalogue refit.

The threshold table reports the percentage of tumours with positive estimated eSS activity among tumours with positive total SBS activity, the percentage of pooled SBS activity attributed to eSS, and the mean per-tumour eSS activity percentage. The profile fractions table gives the fitted eSS fraction for each SBS at each threshold.
