# 🔐 Mi Primer Laboratorio Práctico: Implementación de Firewall Corporativo con pfSense en Entorno Aislado

¡Hola! Bienvenido a este repositorio. Aquí documento mi primer hito práctico en mi camino de aprendizaje en el mundo de las redes y la ciberseguridad: **la instalación, configuración y despliegue desde cero de un firewall perimetral profesional de nivel empresarial utilizando pfSense.**

Siempre he pensado que la teoría es fundamental, pero **nada se compara con ensuciarse las manos y armar las cosas uno mismo.** Enfrentarse a los conceptos académicos en papel o en una presentación a veces puede resultar abstracto y complejo de digerir. Sin embargo, al pasar a la acción y levantar este entorno, toda esa teoría cobró un sentido absoluto y me dio una claridad que la lectura por sí sola no logra transmitir.

---

## 🔥 La Emoción de Ver la Teoría en Acción

No puedo ocultar lo emocionado que estuve durante todo este proceso. Ver cómo conceptos que antes eran solo definiciones técnicas se convertían en "cables invisibles" y flujos de datos reales fue una experiencia increíble. 

Al configurar este laboratorio, logré entender con precisión quirúrgica:
1.  **Cómo se segmenta una red:** Identificando físicamente (y virtualmente) el comportamiento de una zona externa expuesta y una zona interna protegida.
2.  **El rol real de un Firewall:** Que no es un software pasivo, sino la columna vertebral de la seguridad, controlando de forma activa quién entra y quién sale de la organización.
3.  **La magia de la asignación dinámica:** Ver cómo el firewall tomó inmediatamente el control de la infraestructura y asignó recursos automáticamente a los clientes internos.

---

## 🛠️ Arquitectura y Componentes del Laboratorio

Para este despliegue, monté una infraestructura virtualizada utilizando **Oracle VM VirtualBox** en un entorno controlado y aislado de mi red doméstica (un enfoque 100% seguro para realizar auditorías y pruebas posteriores).

La arquitectura consta de los siguientes pilares:

### 1. El Núcleo de Seguridad: pfSense (Firewall)
*   **Interfaz WAN (Red Externa):** Conectada en modo *Adaptador Puente* directamente hacia el router principal. Esto le permite al firewall recibir internet real del "mundo exterior" y actuar como la primera línea de defensa perimetral de mi infraestructura, simulando una IP pública corporativa.
*   **Interfaz LAN (Red Interna):** Configurada de forma estricta y aislada como una **Red Interna** a la que bauticé conceptualmente como **`Red-Corporativa-Segura`**. Esta es una red completamente opaca al exterior, donde el firewall tiene el control total bajo la IP fija `192.168.1.1/24`.

### 2. El Cliente de Auditoría: Kali Linux
*   Una máquina virtual enfocada en pruebas de penetración, cuyo adaptador de red fue completamente "desenchufado" de la red regular de mi casa y conectado directamente al cable virtual de la **`Red-Corporativa-Segura`**.
*   Al encender el sistema, comprobé mediante consola (`ip a`) que la tarjeta `eth0` recibió la dirección IP **`192.168.1.100`** entregada por el servicio DHCP del propio pfSense. ¡El direccionamiento funcionó impecable!

---

## ⚙️ El Proceso de Despliegue Realizado

Aunque no tomé capturas de pantalla en cada clic (¡estaba demasiado concentrado viviendo la experiencia de configuración!), el flujo técnico que ejecuté con éxito fue el siguiente:

1.  **Orquestación de Virtualización:** Creación de las instancias virtuales, asignación de recursos y mapeo del direccionamiento de red inter-máquina.
2.  **Inicialización de pfSense:** Instalación limpia del sistema operativo base del firewall asignando correctamente los puertos WAN y LAN.
3.  **Configuración guiada (Setup Wizard):** Accediendo de forma segura mediante HTTPS (`https://192.168.1.1`) desde el navegador Firefox dentro de Kali Linux.
4.  **Asignación de DNS y Respaldo (Redundancia):** Configuración de las agendas de nombres de dominio utilizando servidores públicos de alta fidelidad y velocidad:
    *   **Servidor Primario:** `1.1.1.1` (Cloudflare) por velocidad y privacidad.
    *   **Servidor Secundario:** `8.8.8.8` (Google) como esquema de contingencia tolerante a fallos.
5.  **Ajuste de Región y Sincronización:** Configuración horaria bajo la zona `America/Santiago` para garantizar la validez temporal en la validación de certificados criptográficos TLS/SSL.
6.  **Apertura Segura WAN:** Desactivación de los bloqueos por defecto de redes privadas (RFC 1918) y redes Bogon únicamente porque la WAN opera dentro de un segmento residencial intermedio.
7.  **Prueba del Lazo Cerrado:** Verificación final exitosa abriendo Google en Kali Linux, confirmando que los datos fluyen a través de las directivas del firewall hacia internet.

---

## 💡 Aprendizajes Clave

Este laboratorio marcó un antes y un después en mi comprensión técnica:
*   **La Libreta de Direcciones (DNS):** Entendí de forma práctica por qué la red necesita traducir nombres humanos a direcciones IP numéricas y la importancia crítica de diseñar redes con esquemas redundantes (contar con más de una "agenda telefónica" por si una falla).
*   **Diferenciación de Capas:** Identificar claramente el aislamiento entre redes privadas locales y la exposición externa.
*   **Seguridad por Diseño:** Comprender el principio de denegación implícita de un firewall antes de aplicar reglas específicas de acceso.

Este es solo el primer paso de muchos. La infraestructura ya está viva, aislada y respondiendo de forma impecable. ¡Listo para lo que venga! 🚀
