# GitHub Actions CI/CD настройка

## Self-hosted github Runner

Первоначальная настройка раннера, делается только 1 раз.

1. Config in

    .github\workflows\deploy.yml

2. Create runner in your repo settings -> actions -> runners -> new self-hosted runner
3. [Install](https://docs.github.com/en/actions/how-tos/manage-runners/self-hosted-runners/add-runners) runner on server
    Do not forget to install as a service (поставить галочку)
4. Если добавляли под службой NETWORK SERVICE пишем команду для работы докера!

    ```bash
    net localgroup docker-users "NT AUTHORITY\NETWORK SERVICE" /add
    ```

## Добавление раннера в репозиторий

см. 2 пункт, по сути там должны быть инструкции
