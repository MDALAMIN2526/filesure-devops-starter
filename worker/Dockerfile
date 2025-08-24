# worker/Dockerfile
FROM python:3.11-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1

WORKDIR /app
RUN apt-get update && apt-get install -y --no-install-recommends curl && rm -rf /var/lib/apt/lists/*

COPY requirements.txt /app/requirements.txt
RUN pip install -r /app/requirements.txt

# Copy worker code
COPY worker/ /app/worker/

# Add a tiny entrypoint that:
# - If JOB_ID is provided, run downloader for that job
# - Else, atomically picks ONE pending job and runs it (so KEDA ScaledJob/ScaledObject works)
RUN python - <<'PY'\n\
import textwrap, pathlib\n\
pathlib.Path('/app/worker_entrypoint.py').write_text(textwrap.dedent('''\n\
import os, sys, time\n\
from datetime import datetime, timedelta\n\
from pymongo import MongoClient, ReturnDocument\n\
\n\
MONGO_URI=os.getenv('MONGO_URI','mongodb://mongo:27017')\n\
DB=os.getenv('MONGO_DB','filesure')\n\
JOBS=os.getenv('JOBS_COLLECTION','jobs')\n\
LOCK_TTL=int(os.getenv('LOCK_TTL_SECONDS','600'))\n\
\n\
def pick_job():\n\
    c=MongoClient(MONGO_URI); db=c[DB]; col=db[JOBS]\n\
    now=datetime.utcnow()\n\
    # unlock expired processing jobs\n\
    col.update_many({\"lock.expiresAt\": {\"$lte\": now}, \"jobStatus\":\"processing\"}, {\"$set\":{\"jobStatus\":\"pending\"},\"$unset\":{\"lock\":\"\"}})\n\
    expires=now+timedelta(seconds=LOCK_TTL)\n\
    doc=col.find_one_and_update({\"jobStatus\":\"pending\"},{\"$set\":{\"jobStatus\":\"processing\",\"lock\":{\"owner\":os.getenv('HOSTNAME','worker'),\"acquiredAt\":now,\"expiresAt\":expires}}},return_document=ReturnDocument.AFTER)\n\
    return str(doc[\"_id\"]) if doc else None\n\
\n\
job_id=os.getenv('JOB_ID') or (sys.argv[1] if len(sys.argv)>1 else pick_job())\n\
if not job_id:\n\
    print('No pending job. Exiting.')\n\
    sys.exit(0)\n\
os.execvp('python',[ 'python','/app/worker/downloader.py', job_id ])\n\
'''))\n\
PY

EXPOSE 9100
HEALTHCHECK --interval=30s --timeout=5s --retries=3 \
  CMD curl -fsS http://127.0.0.1:9100/metrics || exit 1

# Run the entrypoint wrapper (works for KEDA ScaledJob/ScaledObject)
ENTRYPOINT ["python", "/app/worker_entrypoint.py"]
