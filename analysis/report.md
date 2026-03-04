# SCA/OSA analysis report

## Trivy: 

<img src="https://raw.githubusercontent.com/aquasecurity/trivy/2f62c94e971cb1d38246ccea47e525e7c0c04337/docs/imgs/logo-horizontal.svg" height="30%" width="250">

### 1. [bWAPP] AVD-DS-0029 (HIGH): '--no-install-recommends' flag is missed: 'apt get update && apt-get install -y iputils-ping dnsutils' 
- **Суть:** в команде ```apt-get install -y iputils-ping dnsutils``` отсутствует флаг ```--no install-recommends```. Это приводит к установке дополнительных пакетов, которые не требуются приложению. 
- **Риски:** увеличение размера docker-образа, возможное попадание уязвимых или устаревших зависимостей в образ. 
- **Решение:** использовать ```apt-get install -y --no-install-recommends iputils-ping dnsutils```.

### 2. [demo-poc-vulnapp] AVD-DS-0002 (HIGH): Specify at least 1 USER command in Dockerfile with non-root user as argument 
- **Суть:** в Dockerfile отсутствует инструкция ‘USER’. По умолчанию контейнер запускается от имени root. 
- **Риски:** возможное повышение прав (если злоумышленник получит доступ к приложению, он сможет выйти за пределы текущего контейнера с правами root). 
- **Решение:** создать непривилегированного пользователя (```RUN adduser …```) и добавить в Dockerfile строку ```USER <username>```.

### 3. [juice-shop] AVD-DS-0001 (MEDIUM): Specify a tag in the 'FROM' statement for image 'gcr.io/distroless/nodejs22-debian12' 
- **Суть:** используется ```FROM gcr.io/distroless/nodejs22-debian12``` без конкретного тега (у базового образа не указан тег). 
- **Риски:** возможны неожиданные уязвимости или несовместимости, так как при пересборке образа подтянется новая версия с изменённым содержимым. 
- **Решение:** указать фиксированный тег, например ```FROM gcr.io/distroless/nodejs22-debian12:latest-secure```. 

### 4. [vulnapp-bhagavan-bollina] AVD-DS-0026 (LOW): Add HEALTHCHECK instruction in your Dockerfile 
- **Суть:** Dockerfile не содержит инструкции HEALTHCHECK.  
- **Риски:** система оркестрации (например Kubernetes) не сможет автоматически определить, что контейнер “жив”, если процесс зависнет, приложение может оставаться в состоянии “running”, но фактически не работать. 
- **Решение:** добавить, например: ```HEALTHCHECK CMD curl -f http://localhost:8080/health || exit 1```. 

### 5. [vulnapp-meera-subbarao] AVD-DS-0029 (HIGH): '--no-install-recommends' flag is missed: 'apt-get update && apt-get install build-essential maven default jdk cowsay netcat -y &&     update-alternatives --config javac' 
- **Суть:** В команде ```apt-get install build-essential maven default-jdk cowsay netcat y``` не используется флаг ```--no-install-recommends``` при установке пакетов. 
- **Риски:** дополнительные ненужные пакеты увеличивают поверхность для возможных атак. 
- **Решение:** добавить флаг ```--no-install-recommends```. 

</br>

## Grype: 

<img src="https://user-images.githubusercontent.com/5199289/136855393-d0a9eef9-ccf1-4e2b-9d7c-7aad16a567e5.png" height="30%" width="130">

### 6. [bWAPP] apache2 | 2.4.54-1~deb11u1 | 2.4.61-1~deb11u1 | deb | [CVE-2024-38475](https://www.cve.org/CVERecord?id=CVE-2024-38475) | Critical | 93.7% (99th) | 95.0 | (kev) 
- **Суть:** уязвимость Apache в обработке HTTP-запросов, позволяющая злоумышленнику вызвать удалённое выполнение кода (RCE) или отказ в обслуживании (DoS). 
- **Риски:** полный захват управления веб-сервером, возможность дальнейшего проникновения в инфраструктуру. 
- **Решение:** обновить Apache до версии 2.4.61-1~deb11u1. 

### 7. [demo-poc-vulnapp] postgresql | 42.2.5 | 42.2.28 | java-archive | [GHSA-24rp-q3w6-vc56](https://github.com/advisories/GHSA-24rp-q3w6-vc56) | Critical | 0.3% (53rd) | 0.3 
- **Суть:** уязвимость в драйвере JDBC для PostgreSQL. Некорректная обработка входных данных может позволить злоумышленнику получить доступ к данным или выполнить SQL-инъекцию через приложение. 
- **Риски:** утечка конфиденциальных данных, изменение данных в базе данных. 
- **Решение:** обновить библиотеку до версии 42.2.28. 

### 8. [juice-shop] vm2 | 3.9.17 | 3.9.18 | npm | [GHSA-whpj-8f3w-67p5](https://github.com/advisories/GHSA-whpj-8f3w-67p5) | Critical  |  68.0% (98th) |  63.9 
- **Суть:** vm2 используется для песочницы выполнения кода. Уязвимость позволяет злоумышленнику выйти за пределы песочницы и выполнить произвольный код на хосте. 
- **Риски:** выполнение RCE, полный захват контейнера. 
- **Решение:** обновить vm2 до версии 3.9.18. 

### 9. [vulnapp-bhagavan-bollina] tough-cookie | 4.0.0 | 4.1.3 | npm | [GHSA-72xf-g2v4-qvf3](https://github.com/advisories/GHSA-72xf-g2v4-qvf3) | Medium | 6.9% (91st) | 4.0 
- **Суть:** ошибка в обработке cookies может привести к тому, что злоумышленник внедрит вредоносные данные. 
- **Риски:** возможные XSS или CSRF-атаки, нарушение сессий пользователей. 
- **Решение:** обновить пакет до версии 4.1.3. 

### 10. [vulnapp-meera-subbarao] jsoup |1.9.1 | 1.14.2 | java-archive | [GHSA-m72m-mhq2-9p6c](https://github.com/advisories/GHSA-m72m-mhq2-9p6c) | High | 0.5% (65th) | 0.4 
- **Суть:** библиотека jsoup неправильно фильтрует HTML, из-за чего возможны инъекции кода (XSS). 
- **Риски:** выполнение вредоносного js-кода на стороне пользователя, компрометация пользовательских сессий. 
- **Решение:** обновить jsoup до версии 1.14.2.
