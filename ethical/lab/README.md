# Pentest lab (Docker)

| Container  | Role                   | IP              | Internet |
|------------|------------------------|-----------------|----------|
| kali       | Attacker               | 192.168.56.10   | yes      |
| msf2       | Metasploitable 2       | 192.168.56.101  | **no**   |
| juiceshop  | OWASP Juice Shop       | 192.168.56.102  | **no**   |

## Start / stop
    docker compose up -d --build     # first time takes a while (Kali tools ~ several GB)
    docker compose stop              # pause the lab
    docker compose down              # delete containers (= "restore etat-propre")
    docker compose up -d             # fresh clean targets again

## Get a Kali shell
    docker exec -it kali bash

## Isolation checks (Exemple 01, étape 8)
    docker exec kali ping -c 3 192.168.56.101      # must work
    docker exec msf2 ping -c 3 8.8.8.8             # must FAIL (network unreachable)

## Juice Shop
From Kali: `curl http://192.168.56.102:3000`
(not published to Windows on purpose; add `ports: ["127.0.0.1:3000:3000"]` under juiceshop if you want it in your Windows browser)

Files you save in `/root/work` inside Kali end up in `./work` here.
