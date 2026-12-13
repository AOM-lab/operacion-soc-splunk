# Operación SOC con Splunk

Material del lab **Monitorización y operación diaria en SOC con Splunk sobre infraestructura corporativa**: triaje de alertas, gestión de casos, ajuste de reglas, playbooks de actuación y monitorización diaria sobre la infraestructura Windows AD de la empresa ficticia AOM-Technologies, con Splunk como SIEM y DFIR-IRIS para los casos.

La explicación completa, paso a paso, está en la entrada del lab en [aom-sec.com](https://aom-sec.com). Este repositorio contiene los archivos que necesitas para reproducirlo.

## De qué parte

El lab parte de la infraestructura de [Despliegue automatizado](https://github.com/AOM-lab/despliegue-automatico), **versión v1.0**, fases 1 y 2, con un cambio: no se instala Wazuh, porque el SIEM de este lab es Splunk. Sysmon se mantiene en todos los Windows.

## Requisitos

- Los de Despliegue automatizado para la fase 2 (42 GB de RAM para las máquinas, más lo que use el propio Windows).
- Una licencia de Splunk Enterprise:
  - **Developer**: gratuita, 10 GB al día durante 6 meses. Se pide en el portal de desarrolladores de Splunk y la revisan antes de concederla. Solo para desarrollo y pruebas, no para producción.
  - **Prueba de Enterprise**: viene al instalar Splunk, dura 60 días y admite 500 MB al día.
  - La licencia gratuita (Splunk Free) no sirve para este lab: no tiene alertas.

## Preparar el entorno

1. Descarga Despliegue automatizado en su versión v1.0 y este repositorio, en la misma carpeta (por ejemplo `C:\Lab`). El despliegue va en la carpeta `DespliegueAuto`, el mismo nombre que usa su entrada:

   ```powershell
   git clone --branch v1.0 https://github.com/AOM-lab/despliegue-automatico.git DespliegueAuto
   git clone https://github.com/AOM-lab/operacion-soc-splunk.git
   ```

2. Si no tienes las plantillas, créalas con Packer siguiendo la entrada de Despliegue automatizado.

3. Copia los archivos modificados sobre el despliegue:

   ```powershell
   Copy-Item -Path .\operacion-soc-splunk\preparacion-entorno\* -Destination .\DespliegueAuto\ -Recurse -Force
   ```

4. Despliega las fases 1 y 2: opción 2 del menú `.\lab.ps1`, o `.\desplegar.ps1 -Fase 2`.

5. Instala Splunk y DFIR-IRIS a mano siguiendo la entrada del lab.

## Qué cambia respecto al despliegue

| Archivo | Cambio | Motivo |
|---|---|---|
| `ansible/mon01.yml` | Se quita la instalación de Wazuh | MON01 queda libre para Splunk; se mantienen el disco, la red y la hora |
| `ansible/agentes.yml` | Se quitan los agentes de Wazuh y se mantiene Sysmon | Los eventos de Sysmon los recoge el Universal Forwarder de Splunk |
| `ansible/group_vars/firewall/reglas.yml` | Los puertos 1514 y 1515 pasan a ser el 9997 | Es el puerto por el que los forwarders envían a Splunk |
| `desplegar.ps1` | El paso se llama "Monitorizacion: Sysmon" | Coherencia con el cambio |
| `lab.ps1` | Las descripciones de las fases 1 y 2 indican que no hay Wazuh y que Splunk se instala a mano | Que se vea al desplegar qué versión del lab se instala |

Cada línea modificada está en [`cambios-despliegue.diff`](cambios-despliegue.diff). La carpeta `preparacion-entorno` contiene solo los archivos que se copian, para que el comando del paso 3 no deje nada más en el despliegue.

En el despliegue quedan variables y comentarios que mencionan Wazuh (por ejemplo, la contraseña de su panel en `credenciales.yml`). No se usan y no afectan a nada. `agentes-comprobar.yml` comprueba los agentes de Wazuh: en este lab no se usa.

## Estructura

```
preparacion-entorno/    archivos que se copian sobre el despliegue
cambios-despliegue.diff cada línea cambiada respecto a Despliegue automatizado v1.0
splunk/                 configuración de ejemplo, búsquedas y alertas
playbooks/              playbooks de actuación
iris/                   plantillas de casos de DFIR-IRIS
```

## Aviso

No subas a ningún repositorio tu archivo de licencia de Splunk ni tus contraseñas. El `.gitignore` excluye los archivos de licencia.
