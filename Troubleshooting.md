# Troubleshooting Tips


## Tip 1


If you get TLS/SSL Certificate errors when trying to access the website, open up your `docker-compose.yaml` file and change line 4 from
```
image: theultimatecoder/deemixrr:latest
```
to 
```
image: theultimatecoder/deemixrr:nightly
```
This solution was discussed in Issue #5