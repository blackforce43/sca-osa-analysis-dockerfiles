# Composition analysis of dockerfiles from various open-source projects

</br>

**Основной целью является провести анализ [Docker-файлов](https://docs.docker.com/reference/dockerfile/) из открытых репозиториев на наличие уязвимостей и ошибок конфигурации.**

</br>

## Dockerfiles setup

| Репозиторий | Расположение Dockerfile |
| - | - |
| [**Juice Shop**](https://github.com/juice-shop/juice-shop) | ```https://github.com/juice-shop/juice-shop/blob/master/Dockerfile``` |
| [**VulnApp by MeeraSubbarao**](https://github.com/meerasubbarao/vulnapp) | ```https://github.com/meerasubbarao/vulnapp/blob/master/Dockerfile``` |
| [**VulnApp by Bhagavan Bollina**](https://github.com/Bhagavan-Bollina/vulnapp) | ```https://github.com/Bhagavan-Bollina/vulnapp/blob/main/Dockerfile``` |
| [**demo-poc VulnApp**](https://github.com/demo-poc/vulnapp) | ```https://github.com/demo-poc/vulnapp/blob/main/Dockerfile``` |
| [**bWAPP**](https://github.com/lmoroz/bWAPP) | ```https://github.com/lmoroz/bWAPP/blob/master/Dockerfile``` |


Скачивание Docker-файлов для локального использования: 
```bash
curl -O https://github.com/[target repo]/Dockerfile
```
</br>

## SCA/OSA tools setup

| Инструмент | Назначение |
| - | - |
| [**Trivy**](https://github.com/aquasecurity/trivy) | Универсальный security-сканер для поиска уязвимостей в зависимостях/контейнерах (SCA) и проверки IaC, конфигураций и секретов |
| [**Grype**](https://github.com/anchore/grype) | SCA-сканер для поиска [CVE](https://www.cve.org/) в зависимостях, контейнерах и SBOM. |

### Trivy setup and scanning
```bash
wget https://github.com/aquasecurity/trivy/releases/latest/[target release]
tar -xzf [target archive]

sudo mv trivy /usr/local/bin/ # Добавляем в PATH
trivy --version

cd [target directory]
trivy config Dockerfile
```

### Grype setup and scanning
1. Установить [**Docker**](https://www.docker.com/)
2. ```bash
    curl -sSfL https://get.anchore.io/grype | sudo sh -s -- -b /usr/local/bin

    cd [target directory]
    docker build -t myapp:scan . # Grype не сканирует Dockerfile напрямую, поэтому собираем образ
    grype myapp:scan
    ```

</br>

## Security Audit

#### По итогам сканирования 5-ти Dockerfile'ов (по 27 тестов на каждый) Trivy обнаружил 13 ошибок конфигурации:
- CRITICAL: 0
- HIGH: 6
- MEDIUM: 2
- LOW: 5
- UNKNOWN: 0

Подробные описания уязвимостей из Trivy для каждого Dockerfile'ов содержатся в [```report/trivy```](https://github.com/blackforce43/sca-osa-analysis-dockerfiles/tree/main/report/trivy)

---
#### Grype обнаружил порядка 1188 потенциальных уязвимостей разного уровня.
Ознакомиться с подробными результатами можно в [```report/grype```](https://github.com/blackforce43/sca-osa-analysis-dockerfiles/tree/main/report/grype)

</br>

## Conclusion

#### Сканеры проявили себя достаточно не плохо, были найдены потенциальные ошибки разного уровня в конфигурациях Docker-файлов и собранных образов, что означает проблемы с безопасностью в проверяемых приложениях.
#### Также были выборочно взяты 10 различных уязвимостей, проанализированы и представлены с подробным описанием проблемы и методами для её решения в [```analysis/report.md```](https://github.com/blackforce43/sca-osa-analysis-dockerfiles/blob/main/analysis/report.md).
