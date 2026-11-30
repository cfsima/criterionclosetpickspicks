FROM mcr.microsoft.com/playwright/python:v1.65.2-jammy

RUN python3 -m pip install --no-cache-dir playwright==1.65.2

COPY run.sh /usr/local/bin/run.sh
RUN sed -i 's/\r$//' /usr/local/bin/run.sh && chmod +x /usr/local/bin/run.sh

ENTRYPOINT ["/usr/local/bin/run.sh"]
