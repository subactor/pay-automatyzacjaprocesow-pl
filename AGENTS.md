# AGENTS.md — subactor/pay-automatyzacjaprocesow-pl

Follow `/home/tom/github/AGENTS.md` and `.governance/manifest.json`.
- Authentication via PersonAuth (`pay-automatyzacjaprocesow-pl`) is mandatory (`HTTP 401` when unauthenticated).
- Keep channel HMAC secrets strictly outside Git in `/var/www/vhosts/automatyzacjaprocesow.pl/pay-automatyzacjaprocesow-pl-private/channel.config.php`.
- Run `make test` and `wellman check` before claiming done.
