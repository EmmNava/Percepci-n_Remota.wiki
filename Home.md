# 🌐 Guía de Prácticas: Procesamiento de Imágenes Satelitales en SAGA GIS  
*Materia: [Nombre] - Profesor: [Nombre] - Autor: Tu nombre*  

---

## 📌 **Índice**  
1. [Interpretación visual de imágenes (Práctica X-4h)](#1-interpretación-visual-de-imágenes)  
2. [Clasificación no supervisada: K-means/Isodata](#2-clasificación-no-supervisada)  
... *(lista todas las prácticas en orden)*  

---

## 1. Interpretación visual de imágenes (Práctica X-4h)  
**Objetivo**: Identificar características usando composiciones RGB.  

### 📝 Pasos en SAGA GIS  
1. **Cargar bandas Landsat**:  
   - `File > Grid > Load` > Seleccionar bandas 4 (rojo), 3 (verde), 2 (azul).  
2. **Generar composición**:  
   - `Modules > Imagery > RGB Composite` > Asignar bandas.  
3. **Resultado**:  
   ![Falso color](https://via.placeholder.com/400x200?text=Ejemplo+RGB+Landsat) *(reemplaza con tu imagen)*  

---

## 2. Clasificación no supervisada: K-means/Isodata  
**Módulo**: `Imagery > Classification > Cluster Analysis`  
```python
# Parámetros clave:  
- Número de clusters: 5  
- Método: K-means (iteraciones: 100)  