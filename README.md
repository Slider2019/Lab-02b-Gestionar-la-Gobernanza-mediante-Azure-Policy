# Lab 02b: Administrar la Gobernanza mediante Azure Policy
<img width="1557" height="562" alt="FondoREADME" src="https://github.com/user-attachments/assets/0469b632-d3e4-476e-9e65-672cc7f28d93" />


## Índice

1. [Descripción](#descripción)  
2. [Tareas principales](#tareas-principales)  
3. [Resultados esperados](#resultados-esperados)  
4. [Desarrollo del laboratorio](#desarrollo-del-laboratorio)  
   - [Tarea 1: Asignar etiquetas](#tarea-1-asignar-etiquetas)  
   - [Tarea 2: Forzar etiquetas con Azure Policy](#tarea-2-forzar-etiquetas-con-azure-policy)  
   - [Tarea 3: Aplicar etiquetas automáticamente](#tarea-3-aplicar-etiquetas-automáticamente)  
   - [Tarea 4: Configurar bloqueos](#tarea-4-configurar-bloqueos)  
5. [Automatización de las tareas](#automatización-de-las-tareas)  
   - [PowerShell](#powershell)  
   - [Azure CLI](#azure-cli)  
6. [Resultado final](#resultado-final)  
7. [Contribuciones](#contribuciones)  
8. [Licencia](#licencia)  

---

## Descripción

Este laboratorio corresponde al módulo **AZ-104 Microsoft Azure Administrator**, específicamente el **Lab 02b: Manage Governance via Azure Policy**.  
Los laboratorios oficiales se encuentran disponibles en [Microsoft Learning Labs AZ-104](https://microsoftlearning.github.io/AZ-104-MicrosoftAzureAdministrator/).  
El objetivo es practicar la **implementación de planes de gobernanza en Azure** mediante el uso de **Azure Policy**, **etiquetas de recursos (tags)** y **bloqueos de recursos (locks)**.

En este laboratorio se refuerzan los fundamentos de la **gobernanza en la nube**, mostrando cómo las organizaciones pueden estandarizar configuraciones y garantizar el cumplimiento de reglas operacionales. Se explora el uso de **tags** como metadatos clave para identificar propietarios, centros de costos o proyectos, y cómo las políticas de Azure permiten **forzar la aplicación de estas etiquetas** en todos los recursos, evitando la creación de elementos sin la información requerida.

Además, se introduce la capacidad de **remediación automática** mediante políticas que heredan etiquetas desde el grupo de recursos hacia sus recursos hijos, asegurando consistencia y reduciendo la carga administrativa. Este enfoque es esencial en escenarios empresariales donde la trazabilidad y el control de costos son prioritarios.

El laboratorio también aborda la configuración de **resource locks**, una práctica que protege recursos críticos contra modificaciones o eliminaciones accidentales. Al combinar políticas, etiquetas y bloqueos, se establece un marco sólido de gobernanza que complementa otras prácticas de seguridad como **RBAC**.

> 💡 **Nota profesional:**  
Este laboratorio no solo replica los pasos oficiales, sino que además incorpora prácticas de automatización con **Azure CLI** y **PowerShell**, lo que permite reproducir y escalar configuraciones de manera eficiente. Con ello, se prepara el terreno para escenarios avanzados de administración, seguridad y cumplimiento normativo en Azure, acercando el ejercicio a la realidad de la operación empresarial en la nube.

---

## 🧩 Tareas principales

1. Crear y asignar etiquetas mediante el portal de Azure.  
2. Forzar el uso de etiquetas mediante Azure Policy.  
3. Aplicar etiquetas automáticamente con Azure Policy.  
4. Configurar y probar bloqueos de recursos.  
5. Automatizar todas las tareas del laboratorio base mediante **Azure PowerShell** y **Azure CLI** para reproducir y escalar configuraciones.  

---

## 🎯 Resultados esperados

- Recursos etiquetados con metadatos clave (ej. **Cost Center=000**).  
- Políticas que impiden la creación de recursos sin etiquetas.  
- Recursos existentes remediados con etiquetas heredadas.  
- Bloqueos que protegen contra eliminación o modificación accidental.  
- Scripts automatizados que permiten implementar gobernanza de forma repetible y eficiente en distintos entornos.  

---

## Desarrollo del laboratorio

### Tarea 1: Asignar etiquetas

En esta tarea, crearemos y asignaremos una etiqueta a un grupo de recursos de Azure a través del portal. Las etiquetas son un componente crítico de una estrategia de gobernanza, tal como se describe en el **Microsoft Well-Architected Framework** y el **Cloud Adoption Framework**. Las etiquetas permiten identificar rápidamente propietarios de recursos, fechas de expiración, contactos de grupo y otros pares nombre/valor que nuestra organización considere importantes. En esta tarea, asignaremos una etiqueta que identifique el **Centro de Costos** del recurso.  

1. Iniciamos sesión en el portal de Azure: [https://portal.azure.com](https://portal.azure.com).  
2. Buscamos y seleccionamos **Grupos de recursos**.  
3. En **Grupos de recursos**, seleccionamos **+ Crear**.  

**Configuración | Valor**  

- Nombre de la suscripción: Pruebas  
- Nombre del grupo de recursos: `az104-rg2`  
- Ubicación: **East US**   

1. Seleccionamos **Siguiente** y vamos a la pestaña **Etiquetas**. Proporcionamos la información para una nueva etiqueta:  

**Configuración | Valor**  

- Nombre: **Cost Center**  
- Valor: **000**  

1. Seleccionamos **Revisar + Crear**, y luego hacemos clic en **Crear**.  


>💡 Nota <br>
Las etiquetas de Azure son metadatos que consisten en un par clave-valor. Las etiquetas describen un recurso específico en nuestro entorno y permiten organizar y clasificar los recursos de manera lógica.
---

### Tarea 2: Forzar etiquetas con Azure Policy

En esta tarea, asignaremos la directiva integrada **Requerir una etiqueta y su valor en los recursos** al grupo de recursos y evaluaremos el resultado. Azure Policy puede usarse para reforzar configuraciones y, en este caso, la gobernanza de nuestros recursos de Azure.  

1. En el portal de Azure, buscamos y seleccionamos **Directiva (Policy)**.  
2. En la sección de **Autoría**, seleccionamos **Definiciones**. Revisamos la lista de directivas integradas disponibles. También podemos buscar una definición específica.
3. Buscamos la directiva integrada **Requerir una etiqueta y su valor en los recursos**. Seleccionamos y revisamos su definición.  
4. Hacemos clic en **Asignar directiva**.  
5. Especificamos el **Ámbito**:  
   - Suscripción: Pruebas  
   - Grupo de recursos: `az104-rg2`  
   > Nota: Podemos asignar directivas a nivel de grupo de administración, suscripción o grupo de recursos, y también definir exclusiones.  
6. Configuramos las propiedades básicas:  
   - Nombre de la asignación: *Requerir etiqueta Cost Center y su valor en los recursos*  
   - Descripción: *Requerir etiqueta Cost Center y su valor en todos los recursos del grupo de recursos*  
   - Aplicación de la directiva: *Habilitada*  
7. En la pestaña **Parámetros**, definimos:  
   - Nombre de etiqueta: *Cost Center*  
   - Valor de etiqueta: *000*  
8. Revisamos las pestañas de **Remediación** e **Identidad administrada**. Dejamos desmarcada la opción de crear identidad administrada.  
9. Hacemos clic en **Revisar + Crear** y luego en **Crear**.  

### Evaluación de la Tarea 2

1. En el portal buscamos y seleccionamos **Cuentas de almacenamiento**.
2. Seleccionamos **+ Crear**.
3. En la primera pestaña de datos básicos, rellenamos con la siguiente información:
4. Seleccionamos **Revisar y Crear**.
5. Al crear el recurso debería de arrojar el siguiente mensaje de error lo cual es justo lo que buscábamos:

> NOTA <br>
La implementación del recurso de almacenamiento falló porque la cuenta de almacenamiento que intentamos crear no tenía una etiqueta llamada Cost Center con su valor establecido.

> 💡 Nota <br>
Azure Policy es una práctica de seguridad previa al despliegue, mientras que RBAC y los bloqueos de recursos son prácticas de seguridad posteriores al despliegue.

> 💡 Nota <br>
Azure Policy establece convenciones para los recursos. Las definiciones de directiva describen condiciones de cumplimiento y el efecto que se debe aplicar si se cumple la condición. Una condición compara un campo de propiedad de un recurso o un valor con el valor requerido. Existen muchas directivas integradas y también podemos personalizarlas.

### Tarea 3: Aplicar etiquetas automáticamente

En esta tarea, usaremos una nueva definición de directiva para remediar recursos no conformes. Los recursos hijos de un grupo de recursos heredarán la etiqueta **Cost Center** definida en el grupo.  

1. En el portal de Azure, buscamos y seleccionamos **Directiva (Policy)**.  
2. En la sección de **Acceso Rápido**, hacemos clic en **Cumplimiento** y luego en los tres puntos.  
3. Eliminamos la asignación de la directiva anterior (*Requerir una etiqueta y su valor en los recursos*).  
4. Hacemos clic en **Asignar directiva** y seleccionamos el ámbito:  
   - Suscripción: Pruebas  
   - Grupo de recursos: `az104-rg2`  
5. Seleccionamos la definición de directiva: **Heredar una etiqueta del grupo de recursos si falta**.  
6. Configuramos las propiedades básicas:  
   - Nombre de la asignación: *Heredar la etiqueta Cost Center y su valor 000 desde el grupo de recursos si falta*  
   - Descripción: igual al nombre anterior  
   - Aplicación de la directiva: *Habilitada*  
7. En la pestaña **Parámetros**, definimos:  
   - Nombre de etiqueta: *Cost Center*  
8. En la pestaña **Remediación**, habilitamos la opción *Crear una tarea de remediación*.  
   - Nota: Esta definición incluye el efecto *Modify*, por lo que se requiere una identidad administrada.  
9. Hacemos clic en **Revisar + Crear** y luego en **Crear**.  

### Evaluación de la Tarea 3

1. En el portal buscamos y seleccionamos **Cuentas de almacenamiento**.
2. Seleccionamos **+ Crear**.
3. En la primera pestaña de datos básicos, rellenamos con la siguiente información:
4. Seleccionamos **Revisar y Crear**.
5. Al implementar el recurso debería de pasar la verificación.
6. Una vez pase la verificación, ir al recurso y pinchamos en **Etiquetas**.
7. Como se muestra en la imágen, la etiqueta se añadió automaticamente gracias a la tarea de remediación de la política que creamos:


>💡 Nota <br>
La característica de tareas de remediación en Azure Policy se utiliza para llevar los recursos a un estado de cumplimiento según una definición y asignación. Los recursos que no cumplen con una asignación de tipo modify o deployIfNotExist pueden ser corregidos mediante una tarea de remediación.

### Tarea 4: Configurar bloqueos

En esta tarea, configuraremos y probaremos un bloqueo de recursos. Los bloqueos previenen eliminaciones o modificaciones accidentales.  

1. Buscamos y seleccionamos nuestro grupo de recursos `az104-rg2`.  
2. En el menú de **Configuración**, seleccionamos **Bloqueos**.  
3. Hacemos clic en **Agregar** y completamos la información:  
   - Nombre del bloqueo: *rg-lock*  
   - Tipo de bloqueo: *Eliminar* (también existe la opción *Solo lectura*)
4. Intentamos eliminar el grupo de recursos desde la pestaña **Información general**.
   - Ingresamos el nombre del grupo de recursos para confirmar la eliminación.
   - Recibiremos una notificación indicando que la operación fue denegada debido al bloqueo.

> ⚠️ Nota: Para eliminar el grupo de recursos, primero se debe quitar el bloqueo.


### Limpieza de recursos  

Si trabajamos bajo nuestra propia suscripción, eliminamos los recursos del laboratorio para liberar costos.

- En el portal de Azure: seleccionamos el grupo de recursos, hacemos clic en **Eliminar grupo de recursos**, ingresamos el nombre y confirmamos.  
- Con PowerShell:  

  ```powershell
  Remove-AzResourceGroup -Name resourceGroupName
  ```  

- Con Azure CLI:  

  ```bash
  az group delete --name resourceGroupName
  ```  

---

## Automatización de las tareas

### PowerShell

```powershell
#Tarea 1
New-AzResourceGroup -Name az104-rg2 -Location "East US" -Tag @{Cost Center="000"}

#Tarea 2
New-AzPolicyAssignment -Name "Require-Cost Center" `
  -PolicyDefinition (Get-AzPolicyDefinition -Name "Require a tag and its value on resources") `
  -Scope "/subscriptions/<subId>/resourceGroups/az104-rg2" `
  -PolicyParameterObject @{"tagName"="Cost Center";"tagValue"="000"}

#Tarea 3
New-AzPolicyAssignment -Name "Inherit-Cost Center" `
  -PolicyDefinition (Get-AzPolicyDefinition -Name "Inherit a tag from the resource group if missing") `
  -Scope "/subscriptions/<subId>/resourceGroups/az104-rg2" `
  -PolicyParameterObject @{"tagName"="Cost Center"}

#Tarea 4
New-AzResourceLock -LockName "rg-lock" -LockLevel CanNotDelete -ResourceGroupName "az104-rg2"
```

### Azure CLI

```bash
#Tarea 1
az group create --name az104-rg2 --location eastus --tags Cost Center=000

#Tarea 2
az policy assignment create --name "Require-Cost Center" \
  --policy "Require a tag and its value on resources" \
  --scope "/subscriptions/<subId>/resourceGroups/az104-rg2" \
  --params '{"tagName":{"value":"Cost Center"},"tagValue":{"value":"000"}}'

#Tarea 3
az policy assignment create --name "Inherit-Cost Center" \
  --policy "Inherit a tag from the resource group if missing" \
  --scope "/subscriptions/<subId>/resourceGroups/az104-rg2" \
  --params '{"tagName":{"value":"Cost Center"}}'

#Tarea 4
az lock create --name rg-lock --lock-type CanNotDelete --resource-group az104-rg2
```

### Bicep

```bicep
# Tarea 1: Crear grupo de recursos con etiqueta
resource rg 'Microsoft.Resources/resourceGroups@2021-04-01' = {
  name: 'az104-rg2'
  location: 'eastus'
  tags: {
    Cost Center: '000'
  }
}

# Tarea 2: Asignar directiva "Requerir etiqueta y su valor"
resource policyAssignmentRequire 'Microsoft.Authorization/policyAssignments@2021-06-01' = {
  name: 'require-costcenter-tag'
  properties: {
    displayName: 'Require Cost Center tag and its value on resources'
    description: 'Require Cost Center tag and its value on all resources in the resource group'
    policyDefinitionId: '/providers/Microsoft.Authorization/policyDefinitions/<ID-de-la-directiva-integrada>'
    scope: rg.id
    parameters: {
      tagName: {
        value: 'Cost Center'
      }
      tagValue: {
        value: '000'
      }
    }
    enforcementMode: 'Default'
  }
}

# Tarea 3: Asignar directiva "Heredar etiqueta si falta"
resource policyAssignmentInherit 'Microsoft.Authorization/policyAssignments@2021-06-01' = {
  name: 'inherit-costcenter-tag'
  properties: {
    displayName: 'Inherit the Cost Center tag and its value 000 from the resource group if missing'
    description: 'Inherit the Cost Center tag and its value 000 from the resource group if missing'
    policyDefinitionId: '/providers/Microsoft.Authorization/policyDefinitions/<ID-de-la-directiva-integrada-heredar>'
    scope: rg.id
    parameters: {
      tagName: {
        value: 'Cost Center'
      }
    }
    enforcementMode: 'Default'
  }
}

# Tarea 4: Bloqueo de recursos
resource rgLock 'Microsoft.Authorization/locks@2016-09-01' = {
  name: 'rg-lock'
  properties: {
    level: 'CanNotDelete'
    notes: 'Lock to prevent accidental deletion'
  }
}

```

# Plantilla ARM

```json
{
  "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
  "contentVersion": "1.0.0.0",
  "resources": [
    {
      // Tarea 1: Crear grupo de recursos con etiqueta
      "type": "Microsoft.Resources/resourceGroups",
      "apiVersion": "2021-04-01",
      "name": "az104-rg2",
      "location": "eastus",
      "tags": {
        "Cost Center": "000"
      }
    },
    {
      // Tarea 2: Asignar directiva "Requerir etiqueta y su valor"
      "type": "Microsoft.Authorization/policyAssignments",
      "apiVersion": "2021-06-01",
      "name": "require-cost center-tag",
      "properties": {
        "displayName": "Require Cost Center tag and its value on resources",
        "description": "Require Cost Center tag and its value on all resources in the resource group",
        "policyDefinitionId": "/providers/Microsoft.Authorization/policyDefinitions/<ID-de-la-directiva-integrada>",
        "scope": "[resourceGroup().id]",
        "parameters": {
          "tagName": { "value": "Cost Center" },
          "tagValue": { "value": "000" }
        },
        "enforcementMode": "Default"
      }
    },
    {
      // Tarea 3: Asignar directiva "Heredar etiqueta si falta"
      "type": "Microsoft.Authorization/policyAssignments",
      "apiVersion": "2021-06-01",
      "name": "inherit-cost center-tag",
      "properties": {
        "displayName": "Inherit the Cost Center tag and its value 000 from the resource group if missing",
        "description": "Inherit the Cost Center tag and its value 000 from the resource group if missing",
        "policyDefinitionId": "/providers/Microsoft.Authorization/policyDefinitions/<ID-de-la-directiva-integrada-heredar>",
        "scope": "[resourceGroup().id]",
        "parameters": {
          "tagName": { "value": "Cost Center" }
        },
        "enforcementMode": "Default"
      }
    },
    {
      // Tarea 4: Bloqueo de recursos
      "type": "Microsoft.Authorization/locks",
      "apiVersion": "2016-09-01",
      "name": "rg-lock",
      "properties": {
        "level": "CanNotDelete",
        "notes": "Lock to prevent accidental deletion"
      }
    }
  ]
}

```

---

## Resultado final

- Recursos etiquetados con **Cost Center=000**.  
- Políticas que aseguran cumplimiento automático.  
- Bloqueos que protegen contra eliminación accidental.
- Automatización de las tareas del lab.

---

## Contribuciones

Las contribuciones son bienvenidas mediante *pull requests* o *issues* para mejorar documentación y automatización.  

---

## Licencia

Este proyecto se distribuye bajo la **licencia MIT**.
