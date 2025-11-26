# Asgore-Unity
## 👤 Autor

**Ángel David Candelario Rolon**  
*Matrícula:* A01712387

# Proyecto ASGORE – Bullet Hell System (Unity)
_Recreación de patrones de ataque estilo Undertale en Unity_

## Descripción General
Este proyecto implementa un sistema completo de **patrones de disparo tipo bullet hell**, inspirado en peleas estilo *Undertale* (Asgore).  
Incluye:

- Sistema de balas con reutilización (Object Pooling)
- Patrones radiales configurables vía ScriptableObjects
- Contador de balas en pantalla
- Varios patrones de ataque pensados para presionar al jugador y obligarlo a moverse

---

## Arquitectura del Sistema

### 🔸 Bullet
El script `Bullet` controla el movimiento y la duración de cada proyectil.

- Actualiza la posición según su `Velocity` en cada `Update()`.
- Lleva un tiempo de vida interno y, al superar `MAX_LIFE_TIME`, desactiva el objeto con `gameObject.SetActive(false)`.
- Permite que el sistema de pool reutilice las balas sin instanciar o destruir constantemente.

**Dependencias:**  
Funciona junto con `BulletPool`, que reactiva las balas cuando se necesitan.

---

### 🔸 BulletPool
El script `BulletPool` administra un conjunto de balas reutilizables.

- Usa un patrón **Singleton** (`BulletPool.Instance`) para acceso global.
- Crea al inicio una cantidad de balas inactivas (`_initialPoolSize`).
- `RequestBullet()` busca una bala inactiva, la activa y la devuelve; si no hay, crea una nueva.
- `GetActiveBulletCount()` devuelve cuántas balas están activas, útil para la UI.

**Dependencias:**  
Requiere el prefab `Bullet` y el script `Bullet.cs`, que desactiva las balas al terminar su vida útil.

---

### 🔸 BulletCounterUI
El script `BulletCounterUI` muestra en pantalla el número de balas activas en tiempo real.

- Cada frame llama a `BulletPool.Instance.GetActiveBulletCount()`.
- Actualiza un `TextMeshProUGUI` con ese valor (por ejemplo: `Balas: X`).

**Dependencias:**  
Requiere que exista un `BulletPool` en la escena y un objeto de UI con `TextMeshProUGUI` asignado.

---

### 🔸 RadialshotPattern (ScriptableObject)
`RadialshotPattern` es un **ScriptableObject** que almacena los datos de un patrón de disparo radial.

- Define:
  - `Repetitions`: cuántas veces se repite el patrón.
  - `AngleOffsetBetweenReps`: rotación adicional entre repeticiones.
  - `StartWait` y `EndWait`: tiempos de espera antes y después del patrón.
- Contiene una lista de `RadialshotSettings`, que especifican las ráfagas individuales del ataque.

**Dependencias:**  
Depende de la clase `RadialshotSettings`, que describe los ajustes de cada ráfaga.

---

### 🔸 RadialshotSettings
`RadialshotSettings` define los parámetros de una ráfaga dentro del patrón radial.

Incluye:

- Número de balas (`NumberOfBullets`)
- Velocidad (`BulletSpeed`)
- Cooldown entre ráfagas (`CooldownAfterShot`)
- Offsets de fase y ángulo (`PhaseOffset`, `AngleOffset`)
- Máscara angular (`RadialMask`, `MaskAngle`) para limitar el área de disparo

**Dependencias:**  
Es utilizado por `RadialshotPattern` y por los scripts que generan o visualizan los patrones de disparo.

---

### 🔸 RadialShotWeapon
`RadialShotWeapon` se encarga de ejecutar un `RadialshotPattern` mediante una **corutina**.

- Espera el tiempo inicial (`StartWait`).
- Recorre las `Repetitions` del patrón.
- Para cada repetición:
  - Aplica la rotación extra `AngleOffsetBetweenReps` si corresponde.
  - Recorre los `PatternSettings` y llama a `shotAttack.RadialShot(center, aimDirection, settings)`.
  - Respeta el `CooldownAfterShot` de cada ráfaga.
- Tras completar el patrón, espera `EndWait` y libera la bandera interna para poder volver a disparar.

**Dependencias:**

- `RadialshotPattern` y `RadialshotSettings` para obtener los datos del patrón.
- Una clase externa `shotAttack` (no incluida aquí) que implementa el método `RadialShot`, encargado de crear y posicionar las balas.

---

## Patrones de Ataque Implementados

### Ataque 1 – Escalera + Círculo
- Patrón horizontal que genera un efecto de “escalera” en ambos sentidos.
- Se repite **3 veces**, con disparos a **90°** y **–90°**, creando líneas opuestas.
- Se añade un patrón de disparo circular para incrementar la complejidad y generar caos adicional.

---

### Ataque 2 – Tríos Circulares
- Compuesto por **tres patrones circulares**.
- Cada uno se repite **3 veces** en distintos intervalos de tiempo.
- Mantiene presión constante sobre el jugador con oleadas periódicas.

---

### Ataque 3 – Cobertura + Zona Segura
- Cubre una gran parte del área de movimiento del jugador.
- Obliga a desplazarse hacia el lado contrario para evitar ser alcanzado.
- Se ejecuta **dos veces** en direcciones opuestas.
- El segundo disparo incluye una **pequeña zona segura** en la esquina inferior derecha, que el jugador puede aprovechar.

---

### Ataque 4 – Columnas Ascendentes
- Genera columnas de proyectiles que ascienden desde la parte inferior de la pantalla.
- Todas las balas se disparan con un ángulo de **0°**, formando una barrera vertical.
- El jugador debe encontrar huecos entre columnas para esquivar.

---

### Ataque 5 – Lluvia Masiva con Hueco
- Ráfaga masiva de proyectiles que deja solo un pequeño espacio para esquivar.
- El patrón se ejecuta **dos veces**, disparando en sentidos opuestos.
- Diseñado para aumentar la dificultad y exigir precisión en el movimiento del jugador.

---

## Video Demostrativo

Se cuenta con un video demostrativo del proyecto:

> **Asgore Video Demostrativo – Hecho con Clipchamp**

*(Agregar aquí el enlace al video cuando esté disponible, por ejemplo YouTube o Drive.)*

---

## 🛠️ Tecnologías Utilizadas

- **Motor:** Unity  
- **Lenguaje:** C#  
- ScriptableObjects  
- Corutinas (`IEnumerator`, `StartCoroutine`)  
- TextMeshPro para la UI  
- Object Pooling para optimización de balas  

---
