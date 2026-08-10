# GUÍA DE NAVEGACIÓN Y HOMOLOGACIÓN: BIBLIOTECA DE MATERIALES (CSV)

**Contexto:** Los motores de cálculo (`Analisis higrotermico` y `Condensaciones_DITEC`) utilizan bases de datos en formato `.csv` con listados de materiales normados. El Agente de IA debe cruzar (homologar) los nombres comerciales o coloquiales extraídos de las EETT con los nombres exactos de esta lista.

---

## 1. ESTRUCTURA ESPERADA DE LOS CSV DE MATERIALES

Las planillas CSV de materiales oficiales (DITEC / MINVU) generalmente se estructuran en las siguientes columnas principales que el Agente debe identificar:

1. **Categoría / Familia:** (Ej: *Maderas, Aislantes, Pétreos, Metales*). Útil para filtrar rápidamente.
2. **Nombre del Material (Target de Homologación):** (Ej: *Pino radiata, Poliestireno Expandido (EPS), Yeso-Cartón*).
3. **Conductividad Térmica (Lambda - λ):** `[W/mK]`. Factor clave para resistencia térmica.
4. **Factor de Resistencia al Vapor (Mu - μ):** `[-]`. Factor clave para el riesgo de condensación.
5. **Densidad:** `[kg/m3]`.

---

## 2. REGLAS DE HOMOLOGACIÓN PARA EL AGENTE (EETT vs. CSV)

Cuando el Agente Extractor lea una materialidad en el proyecto, debe usar el siguiente **árbol de decisiones semántico** para encontrar su par en el CSV:

### A. Aislantes Térmicos
*   **Si EETT dice:** "Aislapol", "Plumavit", "Polietileno expandido".
*   **Buscar en CSV como:** `Poliestireno expandido` o `EPS`.
*   **Si EETT dice:** "Lana de vidrio", "Aislan", "Lana mineral".
*   **Buscar en CSV como:** `Lana de vidrio` (Filtrar por densidad si aplica, ej. 11 kg/m3).
*   **Si EETT dice:** "Poliuretano proyectado".
*   **Buscar en CSV como:** `Poliuretano` (PUR).

### B. Placas y Revestimientos
*   **Si EETT dice:** "Volcanita", "Knauf", "Placa de yeso", "Yeso cartón".
*   **Buscar en CSV como:** `Placa de yeso cartón`.
*   **Si EETT dice:** "OSB", "Placa estructural", "Madera aglomerada".
*   **Buscar en CSV como:** `Tableros de virutas orientadas (OSB)`.
*   **Si EETT dice:** "Fibrocemento", "Permanit", "Superboard".
*   **Buscar en CSV como:** `Placa de fibrocemento`.

### C. Mampostería y Hormigón
*   **Si EETT dice:** "Ladrillo princesa", "Ladrillo fiscal", "Albañilería".
*   **Buscar en CSV como:** `Ladrillo cerámico` (Verificar si es macizo o hueco).
*   **Si EETT dice:** "Hormigón armado".
*   **Buscar en CSV como:** `Hormigón` (Densidad aprox. 2400 kg/m3).
*   **Si EETT dice:** "Estuco", "Mortero".
*   **Buscar en CSV como:** `Mortero de cemento`.

### D. Maderas (Estructuras y Puentes Térmicos)
*   **Si EETT dice:** "Pino", "Pie derecho de madera".
*   **Buscar en CSV como:** `Madera` o `Pino radiata`.

---

## 3. INSTRUCCIONES DE NAVEGACIÓN PARA SCRIPT (Python / Pandas)

Para que el script orquestador encuentre el material ágilmente sin iterar manualmente, debe ejecutar la siguiente lógica de búsqueda difusa (*fuzzy matching*):

```python
# Lógica recomendada para la IA / Script
def encontrar_material(nombre_eett, df_csv):
    # 1. Normalizar texto (minúsculas, sin tildes)
    busqueda = normalizar(nombre_eett)
    
    # 2. Búsqueda exacta
    match = df_csv[df_csv['Nombre_Normalizado'] == busqueda]
    if not match.empty: return match.iloc[0]
    
    # 3. Búsqueda por palabra clave (Categoría + Keyword)
    # Ej: "OSB" -> Buscar en categoría 'Tableros' que contenga 'OSB' o 'viruta'
    
    # 4. Fallback a IA de similitud semántica (Fuzzy matching > 85%)
    # Si no hay certeza, detener y pedir validación humana.
```

---

## 4. GESTIÓN DE INCONSISTENCIAS DE MATERIALES

*   **Regla de Seguridad:** Si el Agente no puede asegurar con un 90% de confianza que el material de la EETT corresponde al del CSV (Ej: la EETT dice un panel SIP industrial propietario que no sale en el DITEC), el Agente **NO DEBE inventar los valores Lambda o Mu**.
*   **Acción:** Debe clasificar el material como `Requiere_Ficha_Tecnica_Fabricante` en el JSON y poner `"listo_para_calculo": false`.