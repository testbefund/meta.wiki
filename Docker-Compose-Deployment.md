If you want to test out testbefund, you can plop up an instance (API + all 3 clients) with docker-compose (https://docs.docker.com/compose/).

## Run with compose

1. Create a docker-compose.yml and paste the following content into it:
```yaml
version: '3.1'
services:
  testbefund-db:
    image: postgres
    restart: always
    environment:
      POSTGRES_PASSWORD: <DB_PASSWORD>
    volumes:
      - testbefund-db-data:/var/lib/postgresql/data
  testbefund-api:
    image: testbefund/api:master
    environment:
      DB_URL: jdbc:postgresql://testbefund-db:5432/postgres
      DB_USER: postgres
      DB_PASS: <DB_PASSWORD>
      APP_USER: testbefund_admin
      APP_PASS: <APP_PASSWORD>
      DB_DRIVER_CLASS_NAME: org.postgresql.Driver
      TESTBEFUND_ALLOWED_ORIGINS: "http://localhost:20310,http://localhost:20308,http://localhost:20309"
      TESTBEFUND_ALLOWED_HEADERS: "authorization,x-requested-with,content-type"
      HIBERNATE_DDL_AUTO: update
    ports:
      - 20307:8080
  id-web:
    image: testbefund/frontend-id:master
    environment:
      TESTBEFUND_API_URL: 'http://localhost:20307'
      TESTBEFUND_PATIENT_URL: 'http://localhost:20310/#/'
    ports:
      - 20308:80
  input-web:
    image: testbefund/input-ui:master
    environment:
      TESTBEFUND_API_URL: 'http://localhost:20307'
    ports:
      - 20309:80
  patient-web:
    image: testbefund/frontend-patient-pwa:master
    environment:
      TESTBEFUND_API_URL: 'http://localhost:20307'
    ports:
      - 20310:80
volumes:
  testbefund-db-data: {}
```
2. Replace the <DB_PASSWORD> and <APP_PASSWORD> with seperate passwords.
3. Run ``docker-compose up``

## Try it!
1. Go to http://localhost:20308 to create a test
2. Use the lab-id from the created test to update the results @ http://localhost:20309
    1. Credentials will be testbefund_admin and <APP_PASSWORD>
3. Use the QR Code from 1. to open the test container in the read-UI