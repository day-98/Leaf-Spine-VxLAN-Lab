# 🧪 Laboratorio VXLAN Leaf & Spine – Huawei eNSP

## 🎯 **Objetivo del laboratorio**
Implementar una arquitectura **Leaf & Spine** con **VXLAN** para demostrar:
1. Extensión de dominios de capa 2 sobre una red IP.
2. Mapeo flexible entre VLANs y VNIs.
3. Conectividad entre clientes a través de túneles VXLAN.

### ✅ **Resultados esperados:**
- PC-CLIENT 1 ↔ PC-CLIENT 4 a través de **VNI 222**.
- PC-CLIENT 2 ↔ NE a través de **VNI 333**.
- PC-CLIENT 3 ↔ NE a través de **VNI 111**.

---

## 📁 **Estructura del repositorio**
```
configs/
├── CE-1.cfg          # Cliente Edge 1 (VLANs 222, 333)
├── CE-2.cfg          # Cliente Edge 2 (VLANs 111, 222)
├── LEAF1.cfg         # Leaf Switch 1 (VNIs 222, 333)
├── LEAF2.cfg         # Leaf Switch 2 (VNIs 111, 222)
├── SPINE.cfg         # Spine Switch (VNIs 111, 333)
├── NE-1.cfg          # Network Element (VLANs 111, 333 - L3)
└── README.md         # Esta guía
```

---

## 🛠️ **Paso a paso de configuración**

### **1. Topología básica (Underlay)**
- **SPINE**: `10.0.0.0/32` (Loopback0)
- **LEAF1**: `10.1.1.1/32` (Loopback0)
- **LEAF2**: `10.2.2.2/32` (Loopback0)
- Enlaces punto a punto entre Leaf y Spine:
  - LEAF1 ↔ SPINE: `10.10.0.0/30`
  - LEAF2 ↔ SPINE: `10.10.0.4/30`

### **2. Configurar OSPF (Underlay routing)**
```bash
# Ejemplo en LEAF1:
ospf 1 router-id 10.1.1.1
 area 0.0.0.0
  network 10.1.1.1 0.0.0.0
  network 10.10.0.2 0.0.0.0
```

### **3. Crear Bridge Domains y VNIs**
Cada VNI se asocia a un Bridge Domain (BD).

**En LEAF1:**
```bash
bridge-domain 222
 vxlan vni 222

bridge-domain 333
 vxlan vni 333
```

**En LEAF2:**
```bash
bridge-domain 111
 vxlan vni 111

bridge-domain 222
 vxlan vni 222
```

**En SPINE:**
```bash
bridge-domain 111
 vxlan vni 111

bridge-domain 333
 vxlan vni 333
```

### **4. Configurar interfaces NVE (túneles VXLAN)**
Cada NVE apunta a los peers remotos mediante sus IPs Loopback.

**En LEAF1:**
```bash
interface Nve1
 source 10.1.1.1
 vni 222 head-end peer-list 10.2.2.2   # Hacia LEAF2
 vni 333 head-end peer-list 10.0.0.0   # Hacia SPINE
```

**En LEAF2:**
```bash
interface Nve1
 source 10.2.2.2
 vni 111 head-end peer-list 10.0.0.0   # Hacia SPINE
 vni 222 head-end peer-list 10.1.1.1   # Hacia LEAF1
```

**En SPINE:**
```bash
interface Nve1
 source 10.0.0.0
 vni 111 head-end peer-list 10.2.2.2   # Hacia LEAF2
 vni 333 head-end peer-list 10.1.1.1   # Hacia LEAF1
```

### **5. Mapear VLANs a Bridge Domains (subinterfaces)**
**Ejemplo en LEAF1 (GE1/0/1):**
```bash
interface GE1/0/1.222 mode l2
 encapsulation dot1q vid 222
 bridge-domain 222

interface GE1/0/1.333 mode l2
 encapsulation dot1q vid 333
 bridge-domain 333
```

### **6. Configurar switches de borde (CE-1, CE-2)**
- VLANs de acceso en puertos hacia PCs.
- Puertos trunk hacia los Leafs con VLANs permitidas.

**CE-1:**
```bash
vlan batch 222 333
interface GE1/0/1
 port default vlan 222
interface GE1/0/2
 port default vlan 333
interface GE1/0/10
 port link-type trunk
 port trunk allow-pass vlan 222 333
```

### **7. Configurar Network Element (NE-1)**
Interfaces sub con dot1q termination para routing entre VLANs.

```bash
interface GigabitEthernet3/0/0.111
 ip address 10.105.150.1 255.255.255.252
 encapsulation dot1q-termination
 dot1q termination vid 111

interface GigabitEthernet3/0/0.333
 ip address 10.104.141.1 255.255.255.252
 encapsulation dot1q-termination
 dot1q termination vid 333
```

---

## 🔍 **Verificación**

### **1. Comprobar túneles VXLAN**
```bash
display vxlan vni 222
display vxlan vni 333
display vxlan vni 111
```
**Salida esperada:**
```
VNI    BD-ID    State
222    222      up
```

### **2. Verificar conectividad overlay**
Desde los PCs:
```bash
# PC-CLIENT 1 (VLAN 222) → PC-CLIENT 4 (VLAN 222)
ping 192.168.1.2

# PC-CLIENT 2 (VLAN 333) → NE
ping 10.104.141.1

# PC-CLIENT 3 (VLAN 111) → NE
ping 10.105.150.1
```

---

## 📌 **Puntos clave aprendidos**

✅ **VXLAN no es solo "más VLANs":**
- Un VNI puede transportar múltiples VLANs.
- Una misma VLAN puede estar en diferentes VNIs (multi-tenant).
- Los 16 millones de VNIs permiten escalabilidad sin colisiones.

✅ **Arquitectura Leaf & Spine:**
- Underlay: OSPF para rutas entre Leaf y Spine.
- Overlay: VXLAN para túneles lógicos.

✅ **Flexibilidad de mapeo:**
- Bridge Domain → VNI → VLAN.
- Subinterfaces 802.1Q para separar tráfico.



