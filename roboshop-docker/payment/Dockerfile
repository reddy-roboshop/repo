FROM python:3.9
WORKDIR /app
COPY requiremnet.txt .
COPY payments.ini .
COPY *.py .
RUN pip3 install -r requirements.txt
EXPOSE 8080
CMD ["uwsgi", "--ini", "payments.ini"]

