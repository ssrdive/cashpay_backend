
# CashPay Backend

## Docker building and pushing

```sh
docker build -t registry.digitalocean.com/cashpay-tmp-registry/<service-name>:<version> <dir-path>
```
```sh
docker push registry.digitalocean.com/cashpay-tmp-registry/<service-name>:<version>
```

## Helm 

```sh
helm install cashpay ./helm/cashpay # for initial installation

helm uninstall cashpay # for uninstallation

helm upgrade cashpay ./helm/cashpay  # for installation of a new release
```

```sh
helm dependencies update ./helm/cashpay # update dependencies
```# cashpay_backend
