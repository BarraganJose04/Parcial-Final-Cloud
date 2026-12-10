# Examen Final – Cloud Computing

Infraestructura como Código en AWS con **CloudFormation** y **GitHub Actions** para *CloudComputing Electiva S.A.*

## Estructura

```
.github/workflows/
├── deploy.yml        # Crea los 6 stacks en orden (solo desde main)
└── destroy.yml       # Elimina los 6 stacks en orden inverso (manual, escribir DESTROY)
templates/
├── s3.yml            # Stack 1 – Bucket privado: app/, logs/deploy/, logs/debug/
├── iam.yml           # Stack 2 – Política mínimo privilegio, rol EC2, Instance Profile
├── security.yml      # Stack 3 – SG del ALB, SG de la EC2 pública, SG del ASG
├── ec2.yml           # Stack 4 – EC2 Amazon Linux + Elastic IP + Apache + logs a S3
├── alb-asg.yml       # Stack 5 – ALB, Target Group, Launch Template, ASG multi-AZ, Warm Pool
└── automation.yml    # Stack 6 – 4 Scheduled Actions, Launch Template v2, actualización del ASG
app/                  # Proyecto web (se empaqueta como app/app.zip en S3)
bootstrap/
└── github-oidc.yml   # Se crea una sola vez: rol OIDC para GitHub Actions (sin Access Keys)
```

## Stacks y responsables

| Orden | Stack | Plantilla | Responsable |
|---|---|---|---|
| 1 | `S3-<Integrante1>` | s3.yml | Integrante 1 |
| 2 | `IAM-<Integrante1>` | iam.yml | Integrante 1 |
| 3 | `SecurityGroups-<Integrante1>` | security.yml | Integrante 1 |
| 4 | `EC2-<Integrante2>` | ec2.yml | Integrante 2 |
| 5 | `ALB-ASG-<Integrante2>` | alb-asg.yml | Integrante 2 |
| 6 | `Automation-<Integrante2>` | automation.yml | Integrante 2 |

El workflow `deploy.yml` lo desarrolla el Integrante 1 y `destroy.yml` el Integrante 2. Los nombres se configuran en `STUDENT_1` y `STUDENT_2` dentro de ambos workflows.

## Puesta en marcha (una sola vez)

1. En CloudFormation, crear el stack `GitHubActions-OIDC` con `bootstrap/github-oidc.yml` (parámetros: usuario de GitHub y nombre del repo).
2. En GitHub → *Settings → Environments*, crear `production`, limitarlo a la rama `main` y agregar el secreto `AWS_ROLE_ARN` con el Output `RoleArn`.
3. Proteger `main` y `develop`: PR obligatorio, 1 aprobación, descartar aprobaciones obsoletas, exigir aprobación del último push.

## Flujo de trabajo (GitFlow)

`feature/*` → PR a `develop` (aprobado por el otro integrante) → PR de `develop` a `main` → **Deploy** automático.

## Funcionamiento

- La EC2 y las instancias del ASG instalan Apache, descargan `app/app.zip` desde S3, generan `status.html` e `instance.json` (Instance ID, AZ, IPs, fecha, versión) y suben los logs a `logs/deploy/` y `logs/debug/`.
- El script queda como servicio `systemd`, así que las instancias que salen del Warm Pool (detenidas) se vuelven a desplegar al arrancar.
- `automation.yml` crea la versión 2 del Launch Template con una función Lambda (Custom Resource), apunta el ASG a ella e inicia un *instance refresh*. Las 4 acciones programadas se fijan a +15, +25, +35 y +45 minutos de cada despliegue.

## Eliminación

*Actions → Destroy → Run workflow* desde `main`, escribiendo `DESTROY`. El bucket se vacía antes de borrar su stack.
