Aplicación web de gestion de productos para una tienda de alimentos para mascotas.
Solución aplicada en arquitectura de tres capas, desplegada en EC" orquestada con contenedores en AWS EKS.
pipeline CI/CD automatizado mediante github actions.

* Componentes utilizados AWS:
- VPC con subredes públicas y privadas
- EKS Clúster 
- ECR con 3 repositorios front, back y db
- ELB creado por kubernetes
- Auto escalado HPA configurado para front y back
- CloudWatch logs y métricas
- IAM (roles)
- Push de imágenes Docker

* Verificar despliegue
kubectl get pods -n tienda
kubectl get svc -n tienda
kubectl get hpa -n tienda

* HPA escala los pods automáticamente según el uso de la CPU
Ver estado  HPA
kubectl get hpa -n tienda

Ver metricas en tiempo real
kubectl top pods -n tienda
kubectl top nodes

*URL app
http://k8s-tienda-tiendafr-deacc24e28-0dbc327241f212dd.elb.us-east-1.amazonaws.com
