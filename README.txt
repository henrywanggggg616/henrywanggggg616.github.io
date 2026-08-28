PROJECT HENRY — STAGING BUILD
=============================
This build points at  https://henrywanggggg616.github.io  and carries

    <meta name="robots" content="noindex, nofollow">

so nothing gets indexed under a temporary address. Use it to test on real
devices. Do NOT post the link on LinkedIn yet — the share card and the
canonical URL are provisional.

UPLOAD
------
Put the CONTENTS of this folder in the root of a public repository named
    henrywanggggg616.github.io
then Settings -> Pages -> Source: Deploy from a branch -> main -> / (root).
The site appears at https://henrywanggggg616.github.io within a few minutes.

WHEN THE REAL DOMAIN IS READY
-----------------------------
1. Verify the domain first: Settings -> Pages -> add the domain, then add the
   TXT record GitHub gives you. This blocks domain-takeover.
2. DNS at the registrar, for an apex domain (example: haochengwang.com):
     A     @   185.199.108.153
     A     @   185.199.109.153
     A     @   185.199.110.153
     A     @   185.199.111.153
     AAAA  @   2606:50c0:8000::153
     AAAA  @   2606:50c0:8001::153
     AAAA  @   2606:50c0:8002::153
     AAAA  @   2606:50c0:8003::153
     CNAME www henrywanggggg616.github.io
   (GitHub redirects between apex and www automatically once both exist.)
3. Settings -> Pages -> Custom domain -> enter it -> Save. GitHub commits a
   CNAME file to the repo. Then tick "Enforce HTTPS" (can take up to 24h).
4. In index.html, replace every "henrywanggggg616.github.io" with the real
   domain, and DELETE the robots noindex line.
5. Run the URL through LinkedIn Post Inspector once to refresh the card.

NOTE ON THE REPOSITORY
----------------------
GitHub Pages on the free plan requires a PUBLIC repository. The page source
and the whole commit history will be readable by anyone. Nothing here is
confidential, but never commit anything you would not publish — deleting it
later does not remove it from history.
