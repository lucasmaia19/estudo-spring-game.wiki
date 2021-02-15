Achar uma porta em uso, usando o CMD
```
netstat -nao | findstr "8080"
```
Finalizar a porta em uso
```
taskkill /F /PID 13232
```