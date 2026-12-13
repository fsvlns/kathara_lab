\# Kathara lab: PQ 802.1X (EAP-TTLS/PAP, ML-KEM-1024, ML-DSA-87)



Запуск: kathara lstart

В radius:    sed 's/\\r$//' /shared/pq-radius.sh | bash

В nacclient: sed 's/\\r$//' /shared/pq-client.sh | bash



Ожидаемый результат: wpa\_cli status показывает COMPLETED, EAP-TTLS, TLSv1.3, PAP, Authorized.

