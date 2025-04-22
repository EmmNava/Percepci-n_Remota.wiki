## 🌄 Práctica X-4h: Interpretación visual de imágenes Landsat  
**Fecha**: 31-01-2025  

### 🔍 Objetivo  
Identificar usos de suelo mediante composiciones RGB y falso color.  

### 🛠️ Pasos en SAGA GIS  
1. **Cargar bandas**:  
   - `File > Grid > Load` > Seleccionar:  
     - Banda 4 (Rojo)  
     - Banda 3 (Verde)  
     - Banda 2 (Azul)  
2. **Generar composición**:  
   - `Modules > Imagery > RGB Composite` > Asignar bandas.  
3. **Ajustar visualización**:  
   - `Tools > Color Tables` > Elegir paleta "Viridis".  

### 📊 Ejemplo con CDMX  
| Composición | Uso de suelo identificable |  
|-------------|---------------------------|  
| **RGB Natural** (4-3-2) | Áreas urbanas (gris), agua (azul oscuro). |  
| **Falso Color** (5-4-3) | Vegetación (rojo intenso), suelo desnudo (verde amarillento). |  

![Comparación RGB](https://via.placeholder.com/600x200?text=Ejemplo+RGB+vs+Falso+Color) *(Reemplaza con tu imagen)*  

flowchart LR
    A[Imagen Landsat] --> B(Preprocesamiento)
    B --> C[K-means]
    C --> D[Mapa temático]