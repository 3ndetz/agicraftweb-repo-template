
# Troubleshooting

## Github Runner Deploy

Ошибка CI deploy github runner под винду, если у докера нет прав

Будет ошибка деплоя при дкоммите

Run docker compose up -d --build
unable to get image 'web-template-react-frontend': error during connect: in the default daemon configuration on Windows, the docker client must be run with elevated privileges to connect: Get "http://%2F%2F.%2Fpipe%2Fdocker_engine/v1.51/images/web-template-react-frontend/json": open //./pipe/docker_engine: Access is denied.
Error: Process completed with exit code 1.

Попробуем включить autostart в докере ([отсюда](https://stackoverflow.com/questions/57460393/the-docker-client-must-be-run-elevated-to-connect) подсказали)
Не помогло

[Здесь](https://github.com/actions/runner-images/issues/6333) говорят, что под винду это невозможно вообще

Проверим вот [это](https://www.axians-infoma.de/techblog/allow-access-to-the-docker-engine-without-admin-rights-on-windows/)
Install-Module -Name dockeraccesshelper

Import-Module dockeraccesshelper
Add-AccountToDockerAccess "FUM-GLOBAL\TFENSTER"

```bash
Исключение при вызове "AddAccessRule" с "1" аргументами: "Некоторые или ссылки на свойства нельзя преобразовать."
C:\Program Files\WindowsPowerShell\Modules\dockeraccesshelper\0.0.3\Add-AccountToDockerAccess.psm1:67 знак:5
+     $dSec.AddAccessRule($rule)
+     ~~~~~~~~~~~~~~~~~~~~~~~~~~
    + CategoryInfo          : NotSpecified: (:) [], MethodInvocationException
    + FullyQualifiedErrorId : IdentityNotMappedException
```
