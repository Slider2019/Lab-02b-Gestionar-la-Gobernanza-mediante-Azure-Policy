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
<img width="280" height="885" alt="1" src="https://github.com/user-attachments/assets/e2a7a954-29a8-4e78-868c-1a5d425c0ac8" />

3. En **Grupos de recursos**, seleccionamos **+ Crear**.  
<img width="1920" height="557" alt="2" src="https://github.com/user-attachments/assets/2b83596c-175a-43d5-b1a9-4ed9a3039856" />

**Configuración | Valor**  

- Nombre de la suscripción: Pruebas  
- Nombre del grupo de recursos: `az104-rg2`  
- Ubicación: **East US**   
<img width="1005" height="543" alt="3" src="https://github.com/user-attachments/assets/13b6dc85-1f73-4f58-b804-2da0183ad1b7" />

1. Seleccionamos **Siguiente** y vamos a la pestaña **Etiquetas**. Proporcionamos la información para una nueva etiqueta:  

**Configuración | Valor**  

- Nombre: **Cost Center**  
- Valor: **000**  
<img width="982" height="547" alt="4" src="https://github.com/user-attachments/assets/a63aa8c9-f2c5-4e92-9718-1c1ba7de3a75" />
<img width="607" height="597" alt="5" src="https://github.com/user-attachments/assets/0caf420f-6075-47ba-925f-2227494de310" />

1. Seleccionamos **Revisar + Crear**, y luego hacemos clic en **Crear**.  


>💡 Nota <br>
Las etiquetas de Azure son metadatos que consisten en un par clave-valor. Las etiquetas describen un recurso específico en nuestro entorno y permiten organizar y clasificar los recursos de manera lógica.
---

### Tarea 2: Forzar etiquetas con Azure Policy

En esta tarea, asignaremos la directiva integrada **Requerir una etiqueta y su valor en los recursos** al grupo de recursos y evaluaremos el resultado. Azure Policy puede usarse para reforzar configuraciones y, en este caso, la gobernanza de nuestros recursos de Azure.  

1. En el portal de Azure, buscamos y seleccionamos **Directiva (Policy)**.
<img width="1920" height="886" alt="5a" src="https://github.com/user-attachments/assets/45c42e3d-d32f-4166-9677-6e824a41d328" />

2. En la sección de **Creación**, seleccionamos **Definiciones**. Revisamos la lista de directivas integradas disponibles. También podemos buscar una definición específica.
<img width="1920" height="837" alt="6" src="https://github.com/user-attachments/assets/e29ae9a0-ce9b-47d9-8264-d8a0c2600dcc" />

3. Buscamos la directiva integrada **Require a tag and its value on resources**. Seleccionamos y revisamos su definición.
<img width="1891" height="759" alt="8" src="https://github.com/user-attachments/assets/2c00fdf2-02ec-4dda-adb4-a9fc45203c3d" />

4. Hacemos clic en **Asignar directiva**.  
5. Especificamos el **Ámbito**:  
   - Suscripción: Pruebas  
   - Grupo de recursos: `az104-rg2`  
   > Nota: Podemos asignar directivas a nivel de grupo de administración, suscripción o grupo de recursos, y también definir exclusiones.
<img width="1920" height="837" alt="9" src="https://github.com/user-attachments/assets/89bdf631-c65f-4601-afdf-e16446a5a36d" />

6. Configuramos las propiedades básicas:  
   - Nombre de la asignación: *Requerir etiqueta Cost Center y su valor en los recursos*  
   - Descripción: *Requerir etiqueta Cost Center y su valor en todos los recursos del grupo de recursos*  
   - Aplicación de la directiva: *Habilitada*
<img width="1103" height="836" alt="10" src="https://github.com/user-attachments/assets/183686aa-86db-4f55-b16c-14be7750eaab" />

7. En la pestaña **Parámetros**, definimos:  
   - Nombre de etiqueta: *Cost Center*  
   - Valor de etiqueta: *000*
<img width="1130" height="640" alt="11" src="https://github.com/user-attachments/assets/9020c485-7ef2-4874-b194-50e6e3993fb4" />

8. Revisamos las pestañas de **Corrección** e **Identidad administrada**. Dejamos desmarcada la opción de crear identidad administrada.
<img width="1142" height="518" alt="12" src="https://github.com/user-attachments/assets/c255379b-a95f-4bf5-8645-84c1c8a73598" />
<img width="1137" height="725" alt="13" src="https://github.com/user-attachments/assets/53cc06f2-711c-43d5-ba95-e24763023ef8" />

9. Creamos un **Mensaje de no cumplimiento** (OPCIONAL)
<img width="1107" height="838" alt="14" src="https://github.com/user-attachments/assets/2a1b312f-d965-4858-9e44-021b6d3dbdc2" />

10. Hacemos clic en **Revisar + Crear** y luego en **Crear**.  

### Evaluación de la Tarea 2

1. En el portal buscamos y seleccionamos **Centro de almacenamiento**.
<img width="1920" height="832" alt="15" src="https://github.com/user-attachments/assets/a1de6fd5-455e-4137-99c9-7681012a4acb" />

2. Seleccionamos **+ Crear**.
3. En la primera pestaña de datos básicos, rellenamos con la siguiente información:
<img width="762" height="850" alt="16" src="https://github.com/user-attachments/assets/0283c226-1eb7-452d-86c6-9fb02c8d7108" />

4. Seleccionamos **Revisar y Crear**.
5. Al crear el recurso debería de arrojar el siguiente mensaje de error lo cual es justo lo que buscábamos:
<img width="1007" height="840" alt="17" src="https://github.com/user-attachments/assets/a73494a6-ecd8-4a84-9b03-23854f5006a8" />
<img width="1053" height="530" alt="18" src="https://github.com/user-attachments/assets/a4dca6b8-52e9-4e24-8007-17c36701322f" />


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
<img width="1920" height="713" alt="19" src="https://github.com/user-attachments/assets/5affdf7f-7ba1-43b4-bbf9-e8f213d67514" />

3. Eliminamos la asignación de la directiva anterior (*Requerir una etiqueta y su valor en los recursos*).  
4. Hacemos clic en **Asignar directiva** y seleccionamos el ámbito:  
   - Suscripción: Pruebas  
   - Grupo de recursos: `az104-rg2`
<img width="1920" height="835" alt="20" src="https://github.com/user-attachments/assets/5787f9d1-47b0-4713-9687-15f7af5e0a72" />

5. Seleccionamos la definición de directiva: **Inherit a tag from the resource group if missing**.
<img width="1920" height="836" alt="21" src="https://github.com/user-attachments/assets/68f5b0f0-2fbc-4126-bb34-3358e1cb908b" />

6. Configuramos las propiedades básicas:  
   - Nombre de la asignación: *Heredar la etiqueta Cost Center y su valor 000 desde el grupo de recursos si falta*  
   - Descripción: igual al nombre anterior  
   - Aplicación de la directiva: *Habilitada*
<img width="883" height="847" alt="22" src="https://github.com/user-attachments/assets/cd8c3594-c026-49eb-b300-b701e51aa3ef" />

7. En la pestaña **Parámetros**, definimos:  
   - Nombre de etiqueta: *Cost Center*
<img width="930" height="327" alt="23" src="https://github.com/user-attachments/assets/c7d5faac-df29-4a14-866c-2441c0721391" />

8. En la pestaña **Corrección**, habilitamos la opción *Crear una tarea de corrección*.
<img width="907" height="533" alt="24" src="https://github.com/user-attachments/assets/7931b648-71ea-4d18-ae31-c4998490994b" />

   - Nota: Esta definición incluye el efecto *Modify*, por lo que se requiere una identidad administrada.
<img width="876" height="842" alt="25" src="https://github.com/user-attachments/assets/95956330-e5dd-4574-bfce-2a64d97fca34" />

9. Hacemos clic en **Revisar + Crear** y luego en **Crear**.
10. Esperar 5 a 10 minutos a que la Directiva se active
<img width="1920" height="835" alt="28a" src="https://github.com/user-attachments/assets/8fadc577-39d7-4df5-b527-a1ed7a6067b4" />


### Evaluación de la Tarea 3

1. En el portal buscamos y seleccionamos **Cuentas de almacenamiento**.
2. Seleccionamos **+ Crear**.
<img width="1920" height="832" alt="15" src="https://github.com/user-attachments/assets/f83cd8c9-113f-4206-a8f0-e8ec98168ec2" />

3. En la primera pestaña de datos básicos, rellenamos con la siguiente información:
<img width="705" height="852" alt="27" src="https://github.com/user-attachments/assets/6184632b-3cd7-42a4-ae64-16b5fd6b4d60" />

4. Seleccionamos **Revisar y Crear**.
5. Al implementar el recurso debería de pasar la verificación.
<img width="982" height="833" alt="30" src="https://github.com/user-attachments/assets/82240089-6889-4c31-aee0-7abb93c23a44" />
<img width="1537" height="508" alt="31" src="https://github.com/user-attachments/assets/3dfffa95-e75f-468d-9d34-bf716ba795d9" />

6. Una vez pase la verificación, ir al recurso y pinchamos en **Etiquetas**.
7. Como se muestra en la imágen, la etiqueta se añadió automaticamente gracias a la tarea de remediación de la política que creamos:
<img width="1917" height="838" alt="32" src="https://github.com/user-attachments/assets/febb2d5e-afb0-4351-a8ed-4e9d67b92a29" />


>💡 Nota <br>
La característica de tareas de corrección en Azure Policy se utiliza para llevar los recursos a un estado de cumplimiento según una definición y asignación. Los recursos que no cumplen con una asignación de tipo modify o deployIfNotExist pueden ser corregidos mediante una tarea de corrección.

### Tarea 4: Configurar bloqueos

En esta tarea, configuraremos y probaremos un bloqueo de recursos. Los bloqueos previenen eliminaciones o modificaciones accidentales.  

1. Buscamos y seleccionamos nuestro grupo de recursos `az104-rg2`.  
2. En el menú de **Configuración**, seleccionamos **Bloqueos**.
<img width="1917" height="838" alt="33" src="https://github.com/user-attachments/assets/383be543-d6d9-4bc7-abeb-0aed88999b1d" />

3. Hacemos clic en **Agregar** y completamos la información:  
   - Nombre del bloqueo: *rg-lock*  
   - Tipo de bloqueo: *Eliminar* (también existe la opción *Solo lectura*)
<img width="1198" height="838" alt="34" src="https://github.com/user-attachments/assets/8eee8fd8-91f5-4f10-8e84-d8ad85d0fd26" />

4. Intentamos eliminar el grupo de recursos desde la pestaña **Información general**.
   - Ingresamos el nombre del grupo de recursos para confirmar la eliminación.
   - Recibiremos una notificación indicando que la operación fue denegada debido al bloqueo.
<img width="1197" height="835" alt="36" src="https://github.com/user-attachments/assets/a327d715-f2b3-45da-8514-924891898f86" />
<img width="1200" height="836" alt="37" src="https://github.com/user-attachments/assets/425b7f76-6f8a-4941-9c0c-b173e19debd8" />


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
