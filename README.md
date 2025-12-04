# 1. Create volume
docker volume create pgdata

# 2. Run PostgreSQL with volume
docker run -d \
  --name pgdb \
  -e POSTGRES_PASSWORD=pass123 \
  -v pgdata:/var/lib/postgresql/data \
  postgres:16

# 3. Enter DB
docker exec -it pgdb psql -U postgres

# 4. Create table & insert data
CREATE TABLE students (id SERIAL PRIMARY KEY, name VARCHAR(50));
INSERT INTO students (name) VALUES ('Ali'), ('Sara');
SELECT * FROM students;

# 5. Delete container
docker rm -f pgdb

# 6. Start new container with same volume
docker run -d \
  --name pgdb2 \
  -e POSTGRES_PASSWORD=pass123 \
  -v pgdata:/var/lib/postgresql/data \
  postgres:16


# 7. Verify data
docker exec -it pgdb2 psql -U postgres -c "SELECT * FROM students;"

Note: Data should still exist.

