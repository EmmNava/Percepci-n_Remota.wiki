## 📐 Práctica X-2h: Spectral Angle Mapper y SVM-OBIA  
**Fecha**: 03-01-2025  

### ⚙️ Spectral Angle Mapper (SAM)  
1. **Preparar firmas espectrales**:  
   - Crear archivo `.txt` con valores de reflectancia para cada clase.  
2. **Ejecutar SAM**:  
   - `Modules > Imagery > Classification > Spectral Angle`.  
   - Umbral recomendado: **0.1 radianes**.  

### 🤖 Support Vector Machine (SVM)  
**Parámetros clave**:  
```python
- Tipo de kernel: RBF (Radial Basis Function)  
- Parámetro C: 1.0  # Controla el margen de clasificación  
- Gamma: 0.1  # Afecta la flexibilidad del modelo  