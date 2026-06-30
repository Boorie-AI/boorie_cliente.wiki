# Guía de Integración IA

Boorie integra múltiples proveedores de IA para ofrecer asistencia consciente del contexto en tareas de ingeniería hidráulica. Esta guía cubre la configuración, el uso y los flujos de trabajo avanzados.

## Proveedores IA Soportados

Los proveedores soportados, definidos en `backend/services/aiProvider.service.ts`, son: **OpenAI, Anthropic Claude, Google Gemini, OpenRouter y Ollama**.

### Modelos OpenAI GPT
**Ideal para**: Consultas generales de ingeniería hidráulica, generación de código, documentación

- **Modelos**: GPT-4o, GPT-4 Turbo, GPT-4, GPT-3.5 Turbo (y los que OpenAI publique; Boorie consulta la lista de modelos disponibles directamente desde la API)
- **Fortalezas**: Conocimiento amplio, excelente razonamiento, generación de código
- **Casos de Uso**: Cálculos de diseño, resolución de problemas, documentación
- **Clave API**: Requerida desde [OpenAI Platform](https://platform.openai.com)

```typescript
// Configuración (ejemplo conceptual)
{
  provider: 'openai',
  apiKey: 'sk-tu-clave-de-openai',
  model: 'gpt-4-turbo-preview',
  maxTokens: 4000,
  temperature: 0.1
}
```

### Anthropic Claude
**Ideal para**: Escritura técnica, análisis complejo, cumplimiento regulatorio

- **Modelos**: la familia Claude disponible vía API (Claude Sonnet, Claude Haiku, Claude Opus, según la versión vigente en el momento del lanzamiento)
- **Fortalezas**: Precisión técnica, contexto extenso, enfocado en seguridad
- **Casos de Uso**: Generación de informes, cumplimiento de estándares, análisis detallado
- **Clave API**: Requerida desde [Anthropic Console](https://console.anthropic.com)

```typescript
// Configuración (ejemplo conceptual)
{
  provider: 'anthropic',
  apiKey: 'sk-ant-tu-clave',
  model: 'claude-3-5-sonnet-20241022',
  maxTokens: 4000,
  temperature: 0
}
```

### Google Gemini
**Ideal para**: Análisis multimodal, interpretación de datos visuales

- **Modelos**: Gemini Pro y variantes disponibles vía la API de Google Generative Language
- **Fortalezas**: Capacidades multimodales, integración con servicios de Google
- **Casos de Uso**: Análisis de imágenes, interpretación de diagramas, visualización de datos
- **Clave API**: Requerida desde [Google AI Studio](https://aistudio.google.com)

```typescript
// Configuración (ejemplo conceptual)
{
  provider: 'google',
  apiKey: 'tu-clave-de-google',
  model: 'gemini-pro'
}
```

### OpenRouter
**Ideal para**: Acceso a múltiples modelos, optimización de costos

- **Modelos**: catálogo completo de OpenRouter (modelos de múltiples proveedores tras una sola API)
- **Fortalezas**: Variedad de modelos, precios competitivos, API unificada
- **Casos de Uso**: Comparación de modelos, escalado rentable
- **Clave API**: Requerida desde [OpenRouter](https://openrouter.ai)

```typescript
// Configuración (ejemplo conceptual)
{
  provider: 'openrouter',
  apiKey: 'sk-or-tu-clave',
  model: 'anthropic/claude-3-sonnet',
  baseURL: 'https://openrouter.ai/api/v1'
}
```

### Ollama (IA Local)
**Ideal para**: Proyectos sensibles a la privacidad, uso sin conexión

- **Modelos**: cualquier modelo instalado localmente (Llama, Mistral, modelos personalizados, etc.); Boorie detecta automáticamente los modelos disponibles en tu instalación de Ollama
- **Fortalezas**: Privacidad total, sin costos de API, personalizable
- **Casos de Uso**: Proyectos confidenciales, entornos aislados
- **Configuración**: Instalar [Ollama](https://ollama.com) localmente

```typescript
// Configuración (ejemplo conceptual)
{
  provider: 'ollama',
  baseURL: 'http://127.0.0.1:11434',
  model: 'llama2:7b'
}
```

## Configuración

### 1. Configuración de Proveedores

#### En los Ajustes de la Aplicación
1. Navega a **Ajustes** -> **Proveedores IA**
2. Haz clic en **Añadir Proveedor**
3. Selecciona el tipo de proveedor
4. Introduce las credenciales API
5. Prueba la conexión
6. Establece como predeterminado (opcional)

Las claves API se cifran y se persisten en la base de datos local (tabla `AIProvider`).

#### Variables de Entorno (alternativa para desarrollo)
```env
# OpenAI
OPENAI_API_KEY=sk-tu-clave-de-openai

# Anthropic
ANTHROPIC_API_KEY=sk-ant-tu-clave-de-anthropic
```

> Google, OpenRouter y Ollama no usan variables de entorno predefinidas en el código actual: se configuran desde **Ajustes → Proveedores IA**.

### 2. Parámetros del Modelo

#### Ajustes de Temperatura
- **0.0-0.2**: Cálculos precisos, respuestas factuales
- **0.3-0.7**: Equilibrio entre creatividad y precisión
- **0.8-1.0**: Soluciones creativas, lluvia de ideas

#### Gestión de Ventana de Contexto
- **Contexto Corto** (1K-4K tokens): Cálculos rápidos
- **Contexto Medio** (8K-16K tokens): Análisis estándar
- **Contexto Largo** (32K+ tokens): Informes exhaustivos

## Interfaz de Chat

### 1. Chat Básico
```
Usuario: Calcula la pérdida por fricción en una tubería de 300mm de diámetro con 150 L/s de caudal

IA: Te ayudaré a calcular la pérdida por fricción de tu tubería.

Parámetros dados:
- Diámetro de tubería: 300 mm (0.3 m)
- Caudal: 150 L/s (0.15 m³/s)

Usando la ecuación de Darcy-Weisbach:
hf = f × (L/D) × (V²/2g)

Primero, calculemos la velocidad:
Área = π × (D/2)² = π × (0.15)² = 0.0707 m²
Velocidad = Q/A = 0.15/0.0707 = 2.12 m/s

[Continúa con cálculo detallado...]
```

### 2. Respuestas Conscientes del Contexto
Boorie proporciona contexto automático sobre:

#### Datos del Proyecto Actual
- Topología de red y componentes
- Resultados recientes de simulación
- Especificaciones y restricciones del proyecto
- Miembros del equipo y permisos

#### Estándares Regionales
- Regulaciones y códigos locales
- Especificaciones de materiales
- Requisitos de seguridad
- Guías de diseño

#### Conocimiento Técnico (RAG)
- Documentación recuperada del Centro de Sabiduría Unificado
- Resultados de análisis previos
- Comparaciones de rendimiento

### 3. Funciones Avanzadas de Chat

#### Conversaciones Multi-turno
```
Usuario: Analiza la distribución de presión en Red-01

IA: He analizado la distribución de presión en tu red. Estos son los hallazgos principales:

1. Presión mínima: 15.2 m en Nodo J-45
2. Presión máxima: 87.3 m en Nodo J-12
3. 3 nodos por debajo de la presión mínima (20 m)

¿Te gustaría que sugiera soluciones para las áreas de baja presión?

Usuario: Sí, enfócate en las soluciones más rentables

IA: Basándome en un análisis de rentabilidad, estas son mis recomendaciones:

1. Instalar bomba de refuerzo en Nodo J-40 (€15,000)
   - Beneficios: Mejora la presión para 12 nodos
   - ROI: 3.2 años

2. Aumentar diámetro de tubería de J-23 a J-45 (€8,500)
   - Beneficios: Reduce pérdida de carga en 8.3 m
   - ROI: 2.1 años (recomendado)

[Continúa con análisis detallado...]
```

#### Integración de Documentos
- Subir documentos técnicos para análisis IA
- Referenciar estándares y regulaciones
- Extraer datos de planos y especificaciones
- Generar informes de cumplimiento

## Herramientas Potenciadas por IA

### 1. Asistente de Diseño Inteligente

Los siguientes son ejemplos ilustrativos del tipo de razonamiento y formato de respuesta que se busca en el asistente; los valores numéricos son ejemplos, no resultados reales.

#### Optimización de Dimensionamiento de Tuberías
```
Usuario: Optimiza los tamaños de tubería para costo mínimo manteniendo 20m de presión mínima

Respuesta IA (ejemplo):
Analizaré los tamaños de tubería de tu red:

Costo actual de la red: €145,230
Costo optimizado de la red: €128,940 (reducción del 11.3%)

Cambios recomendados:
- Tubería P-01: 400mm → 350mm (ahorro €3,200)
- Tubería P-15: 250mm → 300mm (costo €2,100, mejora presión)
- Tubería P-23: 200mm → 250mm (costo €1,800, elimina cuello de botella)

Ahorro neto: €16,290
Cumplimiento de presión: 100% (todos los nodos > 20m)
```

### 2. Analítica Predictiva (orientativo)

#### Pronóstico de Demanda
- Análisis de consumo histórico
- Proyecciones de crecimiento poblacional
- Impacto del desarrollo industrial

#### Programación de Mantenimiento
- Modelos de envejecimiento de componentes
- Análisis de probabilidad de fallo
- Optimización costo-beneficio

### 3. Cumplimiento Regulatorio

#### Verificación de Estándares
```
Usuario: Verifica el cumplimiento NOM-127-SSA1 para conexiones residenciales

Respuesta IA (ejemplo):
Análisis de Cumplimiento NOM-127-SSA1:

CUMPLE:
- Presión mínima: 22.5 m (requerido: 20 m)
- Presión máxima: 48.3 m (límite: 50 m)

ATENCIÓN REQUERIDA:
- Cloro residual: 0.18 mg/L en Nodo J-67 (mín: 0.2 mg/L)

RECOMENDACIONES:
1. Instalar cloración automática en Nodo J-60
2. Revisar sistema de filtración en planta de tratamiento
3. Implementar monitoreo continuo en puntos críticos
```

## Integración de Analíticas

Boorie rastrea el uso de IA con Microsoft Clarity para optimización del producto:

```typescript
// Seguimiento de interacción IA
trackAIUsage({
  provider: 'openai',
  model: 'gpt-4-turbo',
  query_type: 'hydraulic_calculation',
  response_time: 1250,
  success: true
});
```

Consulta [Integración de Analíticas](Integracion-Analiticas-ES.md) para más detalles sobre qué se registra y cómo controlarlo.

## Seguridad y Privacidad

### 1. Protección de Datos
- Claves API cifradas en la base de datos local
- Procesamiento local disponible vía Ollama, sin enviar datos a la nube

### 2. Controles de Privacidad

#### Ajustes de Compartición de Datos (ejemplo conceptual)
```typescript
{
  shareProjectData: false,        // Nunca compartir detalles del proyecto
  shareCalculationInputs: true,   // Permitir parámetros de cálculo
  shareResults: false,            // Nunca compartir resultados de simulación
  localProcessingOnly: false      // Usar IA en la nube con controles de privacidad
}
```

## Flujos de Trabajo Avanzados

### 1. Conjunto Multi-Modelo (concepto)

Usar múltiples proveedores IA para análisis complejo combinando sus fortalezas (por ejemplo, un proveedor para razonamiento estructural y otro para inspección visual de imágenes), consolidando después los resultados en un único informe.

### 2. Modelos Personalizados de Ollama

Para organizaciones con necesidades específicas, Ollama permite crear modelos personalizados con un `Modelfile`:

```bash
# Crear modelo personalizado de ingeniería hidráulica
ollama create hydraulic-engineer -f ./Modelfile
```

```
# Contenido del Modelfile
FROM llama2:7b
SYSTEM You are a hydraulic engineering expert specializing in water distribution systems. You follow Mexican NOM standards and use metric units.
```

> No existe actualmente un SDK público independiente de Boorie para integraciones externas; la integración con proveedores IA se realiza internamente a través de `backend/services/aiProvider.service.ts` y los manejadores IPC de Electron.

## Solución de Problemas

### Problemas Comunes

#### Fallos de Conexión API
1. **Verificar Clave API**: Comprobar formato y permisos de la clave
2. **Conectividad de Red**: Probar conexión a internet
3. **Límites de Tasa**: Monitorear cuotas de uso
4. **Estado del Servicio**: Verificar páginas de estado del proveedor

#### Calidad de Respuesta Deficiente
1. **Gestión de Contexto**: Proporcionar consultas claras y específicas
2. **Selección de Modelo**: Usar el modelo apropiado para el tipo de tarea
3. **Ajuste de Parámetros**: Ajustar temperatura y longitud de contexto
4. **Ingeniería de Prompts**: Refinar la estructura de la consulta

#### Problemas de Rendimiento
1. **Optimización de Modelo**: Elegir modelos más rápidos para tareas simples
2. **Procesamiento Local**: Usar Ollama para privacidad y velocidad

## Mejores Prácticas

### 1. Diseño de Consultas
- Ser específico sobre requisitos y restricciones
- Incluir contexto relevante (unidades, estándares, ubicación)
- Pedir explicaciones paso a paso
- Solicitar múltiples alternativas de solución

### 2. Selección de Modelo
- **Cálculos rápidos**: modelos "rápidos/ligeros" de cada familia (p.ej. GPT-3.5/4o-mini, Claude Haiku)
- **Análisis complejo**: modelos "grandes" de cada familia (p.ej. GPT-4, Claude Sonnet/Opus)
- **Análisis visual**: modelos con capacidades multimodales (Gemini, GPT-4o)
- **Sensible a la privacidad**: modelos locales de Ollama

### 3. Optimización de Costos
- Usar contexto más corto para consultas simples
- Agrupar consultas similares
- Monitorear uso con analíticas

### 4. Aseguramiento de Calidad
- Siempre verificar cálculos IA de forma independiente
- Cruzar referencias con estándares y regulaciones
- Revisar sugerencias con ingenieros experimentados
- Mantener el juicio profesional en la toma de decisiones

---

**Próximos Pasos**: Explora [Integración WNTR](Integracion-WNTR-ES.md) para combinar las perspectivas de IA con modelado hidráulico avanzado.
