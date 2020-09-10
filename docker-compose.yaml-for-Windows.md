### Save this file as `docker-compose.yaml`

```yaml
version: '3'
services:
    deemixrr:
        image: theultimatecoder/deemixrr:latest
        environment:
            # Connectionstring for the database
            - ConnectionStrings__DefaultConnection=server=mssql;uid=sa;pwd=THIS-IS-A-NOT-SECURE-PASSWORD-MSSQL;database=Deemixrr;pooling=true
            # Hangfire dashboard
            - Hangfire__DashboardPath=/autoloaderjobs
            - Hangfire__Password=THIS-IS-A-NOT-SECURE-PASSWORD-HANGFIRE
            - Hangfire__Username=Deemixrr
            - Hangfire__Workers=2
            # Configure the cron expression for your job
            - JobConfiguration__GetUpdatesRecurringJob=0 2 * * *
            - JobConfiguration__SizeCalculatorRecurringJob=0 12 * * *
            - Kestrel__EndPoints__Http__Url=http://0.0.0.0:5555
            # Use the id command in your shell to determine the ids
            - PGID=1234
            - PUID=1234
        ports:
            #remove this if you use something like nginx reverse-proxy
            - 5555:5555
        depends_on:
            - mssql
        volumes:
            # Mount the deemix config files
            - C:\Software\deemixrr\deemix-config:/config/.config/deemix
            # Mount your media folder
            - C:\Music:/mnt/unionfs
    mssql:
        image: microsoft/mssql-server-linux:latest
        environment:
            - SA_PASSWORD=THIS-IS-A-NOT-SECURE-PASSWORD-MSSQL
            - ACCEPT_EULA=Y
        volumes:
            # Persist the db files
            - C:\Software\deemixrr\mssql-data:/var/opt/mssql
```

### What you need to change
- Search for `THIS-IS-A-NOT-SECURE-PASSWORD-MSSQL` and replace it with something more secure
- Search for `THIS-IS-A-NOT-SECURE-PASSWORD-HANGFIRE` and replace it with something more secure
