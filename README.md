# postgres.SQL 


CREATE OR REPLACE FUNCTION capturar_balance(p_id_user INT)
RETURNS NUMERIC(10,2)
LANGUAGE plpgsql
AS $$
DECLARE
    current_balance NUMERIC(10,2);
BEGIN
    SELECT balance
    INTO current_balance
    FROM customers
    WHERE id_user = p_id_user;

    IF current_balance IS NULL THEN
        RAISE EXCEPTION 'Este usuario no existe';
    END IF;



SELECT capturar_balance(1);
    RETURN current_balance;
END;
$$; 


SELECT capturar_balance(1);


SELECT capturar_balance(99);


CREATE OR REPLACE PROCEDURE transferir_dinero(
    origin INT,
    destination INT,
    amount NUMERIC(10,2)
)
LANGUAGE plpgsql
AS $$
DECLARE
    origin_balance NUMERIC(10,2);
    destination_balance NUMERIC(10,2);
BEGIN

    IF amount <= 0 THEN
        RAISE EXCEPTION 'El monto a transferir debe ser mayor que cero';
    END IF;

    SELECT balance
    INTO origin_balance
    FROM customers
    WHERE id_user = origin;

    IF origin_balance IS NULL THEN
        RAISE EXCEPTION 'El usuario origen no existe';
    END IF;

    SELECT balance
    INTO destination_balance
    FROM customers
    WHERE id_user = destination;

    IF destination_balance IS NULL THEN
        RAISE EXCEPTION 'El usuario destino no existe';
    END IF;

    IF origin_balance < amount THEN
        RAISE EXCEPTION 'Fondos insuficientes. Balance disponible: %', origin_balance;
    END IF;

    UPDATE customers
    SET balance = balance - amount
    WHERE id_user = origin;

    UPDATE customers
    SET balance = balance + amount
    WHERE id_user = destination;

    COMMIT;

    RAISE NOTICE 'Transferencia realizada correctamente. Monto transferido: %', amount;

EXCEPTION
    WHEN OTHERS THEN
        ROLLBACK;
        RAISE;
END;
$$; 

SELECT * FROM customers;

SELECT capturar_balance(1); 

CREATE TABLE customers (
    id_user SERIAL PRIMARY KEY,
    fname VARCHAR NOT NULL,
    lname VARCHAR NOT NULL,
    balance NUMERIC(10, 2) NOT NULL
);

INSERT INTO customers (fname, lname, balance)
VALUES
('Juan', 'Santana', 10000),
('Pablo', 'Sánchez', 500),
('María', 'Sosa', 500); 

SELECT capturar_balance(1);

CALL transferir_dinero(1, 2, 1000);
