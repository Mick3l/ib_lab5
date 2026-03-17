FROM python:3.8
WORKDIR /app
RUN useradd -m appuser
ADD app/requirements.txt /app/requirements.txt
RUN pip install -r requirements.txt
RUN chown -R appuser:appuser /app
USER appuser
CMD python routes.py
