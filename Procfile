# 2026-07-30 COST FIX. This service was $69.71 of an $84.80 Railway bill (82%), and the
# split was Memory $84.30 vs CPU $0.19 - it was not working, it was sitting there holding RAM.
# Cause: --workers 2 --max-requests 1000 meant workers NEVER recycled at this traffic
# (a few PDFs a night), and Python does not reliably return freed memory to the OS, so one
# large job's high-water RSS was billed 24/7 for the rest of the month, twice over.
# 1 worker is ample for this load; recycling every ~25 requests caps RSS growth.
web: gunicorn --bind 0.0.0.0:$PORT --workers 1 --timeout 120 --max-requests 25 --max-requests-jitter 5 app:app
