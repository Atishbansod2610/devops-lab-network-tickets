# Tickets

Fill in one section per ticket. Write the hypothesis BEFORE you run the command that tests it.

## shop.clippy.test

- Symptom: Shop hostname could not be resolved.
- My hypothesis: The hostname is missing from /etc/hosts.
- Command that proved it, and what it showed: getent hosts shop.clippy.test returned nothing.
- Cause: Missing hostname mapping.
- Fix: Added 127.0.0.1 shop.clippy.test to /etc/hosts.

## blog.clippy.test

- Symptom: Blog returned 502 Bad Gateway.
- My hypothesis: The gateway is forwarding to the wrong port.
- Command that proved it, and what it showed: sudo ss -ltnp showed the blog service listening on port 9102, not 9112.
- Cause: Incorrect upstream port in routes.conf.
- Fix: Changed upstream from 127.0.0.1:9112 to 127.0.0.1:9102.

## reports.clippy.test

- Symptom: Reports returned 504 Gateway Timeout.
- My hypothesis: The gateway timeout is shorter than the backend response time.
- Command that proved it, and what it showed: curl -v http://reports.clippy.test:8080 returned 504 after 2 seconds. setup.sh showed the reports backend has a 4-second delay.
- Cause: Gateway timeout was 2 seconds, but the backend needed 4 seconds.
- Fix (now), and the better long-term fix: Increased gateway timeout to 5 seconds. Long-term, investigate and optimize the slow backend.

## admin.clippy.test

- Symptom: Admin panel returned 502 Bad Gateway.
- My hypothesis: The gateway is connecting to the wrong IP address.
- Command that proved it, and what it showed: sudo ss -ltnp showed admin listening on 127.0.0.1:9104.
- Cause: Incorrect upstream IP address in routes.conf.
- Fix: Changed upstream from 127.0.0.2:9104 to 127.0.0.1:9104.
