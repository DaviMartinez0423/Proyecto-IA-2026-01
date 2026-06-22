# Pruebas del Chatbot - Enfócate Más

## Requisitos Previos

```bash
# Iniciar el servidor
/Users/mariavalencia/Downloads/enfocatemas-chatbot/venv/bin/python -m uvicorn src.integrations.gateway:app --reload --port 8000
```

## 1. Autenticación por Teléfono (Login Directo)

**Flujo:** El usuario ingresa su número de teléfono y se valida directamente contra la BD.

```bash
# Sesión nueva - Login por teléfono
curl -X POST http://localhost:8000/chat/web \
  -H "Content-Type: application/json" \
  -d '{"session_id": "login-phone-1", "message": "+57 3874290099", "user_id": ""}'
```

**Respuesta esperada:**
```json
{
  "session_id": "login-phone-1",
  "response": "✅ Hola, Sofia Gomez. ¿En qué te puedo ayudar?",
  "timestamp": "..."
}
```

---

## 2. Recuperación de Credenciales

**Flujo:** Usuario no recuerda sus datos → Verificación en 4 pasos:
1. Nombre
2. Tiene hermano (Sí/No)
3. Colegio
4. Teléfono

```bash
# Paso 1: Iniciar recuperación
curl -X POST http://localhost:8000/chat/web \
  -H "Content-Type: application/json" \
  -d '{"session_id": "recovery-1", "message": "no me acuerdo", "user_id": ""}'
# → "¿Cómo te llamas?"

curl -X POST http://localhost:8000/chat/web \
  -H "Content-Type: application/json" \
  -d '{"session_id": "recovery-1", "message": "Sofia Gomez", "user_id": ""}'
# → "¿Tienes algún hermano?" ( Sofía Gomez tiene SI )

curl -X POST http://localhost:8000/chat/web \
  -H "Content-Type: application/json" \
  -d '{"session_id": "recovery-1", "message": "si", "user_id": ""}'
# → "¿De qué colegio eres?"

curl -X POST http://localhost:8000/chat/web \
  -H "Content-Type: application/json" \
  -d '{"session_id": "recovery-1", "message": "Instituto Central", "user_id": ""}'
# → "¿Cuál es tu número de teléfono?"

curl -X POST http://localhost:8000/chat/web \
  -H "Content-Type: application/json" \
  -d '{"session_id": "recovery-1", "message": "+57 3874290099", "user_id": ""}'
# → Credenciales (correo y contraseña)
```

---

## 3. Consulta de Pagos (Requiere Autenticación)

**Flujo:** Usuario autenticado consulta pagos.

```bash
# Primero autenticarse
curl -X POST http://localhost:8000/chat/web \
  -H "Content-Type: application/json" \
  -d '{"session_id": "pagos-1", "message": "+57 3874290099", "user_id": ""}'

# Luego consultar pagos
curl -X POST http://localhost:8000/chat/web \
  -H "Content-Type: application/json" \
  -d '{"session_id": "pagos-1", "message": "cuánto debo?", "user_id": ""}'
```

**Respuesta esperada:**
```
💰 Estado de Cuenta:
• Pensión: $48.772 pagado / $45.290 pendiente
• Clases: $120.000 pagado / $120.000 pendiente

✅ Saldo a favor: $3.482
```

---

## 4. Consulta de Asistencia

```bash
curl -X POST http://localhost:8000/chat/web \
  -H "Content-Type: application/json" \
  -d '{"session_id": "asistencia-1", "message": "+57 3874290099", "user_id": ""}'

curl -X POST http://localhost:8000/chat/web \
  -H "Content-Type: application/json" \
  -d '{"session_id": "asistencia-1", "message": "ver mi asistencia", "user_id": ""}'
```

**Respuesta esperada:**
```
📚 Resumen de Asistencia:
• Total clases: 44
• Asistidas: 30 (68%)
  - Con pago: 15
  - Sin pago: 15
• No asistió: 14

✅ Asististe a la última clase ✓
```

---

## 5. Preguntas FAQ (Sin Autenticación)

**Flujo:** Información pública desde documentos.

```bash
curl -X POST http://localhost:8000/chat/web \
  -H "Content-Type: application/json" \
  -d '{"session_id": "faq-1", "message": "cuáles son los horarios?", "user_id": ""}'
```

**Respuesta:** Información sobre horarios desde los documentos ingested.

---

## 6. Menú de Bienvenida

```bash
curl -X POST http://localhost:8000/chat/web \
  -H "Content-Type: application/json" \
  -d '{"session_id": "bienvenida-1", "message": "hola", "user_id": ""}'
```

**Respuesta esperada:**
```
Hola 👋, soy el asistente virtual de Enfócate Más. Puedo ayudarte con:
• 📚 Preguntas frecuentes sobre la institución
• 🔐 Inicio de sesión
• 💳 Consulta de pagos y saldos
• 📝 Estado de matrícula

¿Sobre qué tema necesitas información?
```

---

## 7. Casos de Prueba - WhatsApp (Twilio)

### 7.1 Verificación de Webhook
```bash
curl -X GET "http://localhost:8000/webhook/twilio?hub.mode=subscribe&hub.verify_token=enfocate_verify_token_2025&hub.challenge=test_challenge"
```

### 7.2 Mensaje entrante desde Twilio
```bash
curl -X POST http://localhost:8000/webhook/twilio \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "From=whatsapp:+573874290099&Body=hola&MessageSid=test123"
```

---

## 8. Casos de Error

### 8.1 Teléfono no registrado
```bash
curl -X POST http://localhost:8000/chat/web \
  -H "Content-Type: application/json" \
  -d '{"session_id": "error-1", "message": "+57 300 999 9999", "user_id": ""}'
# → "El teléfono no está registrado"
```

### 8.2 Intent no reconocido
```bash
# mensaje random sin sentido
curl -X POST http://localhost:8000/chat/web \
  -H "Content-Type: application/json" \
  -d '{"session_id": "error-2", "message": "xkdzpq", "user_id": ""}'
# → Respuesta de soporte / fallback
```

### 8.3 Consulta de pagos sin autenticación
```bash
curl -X POST http://localhost:8000/chat/web \
  -H "Content-Type: application/json" \
  -d '{"session_id": "error-3", "message": "cuánto debo?", "user_id": ""}'
# → "Para consultar... necesitas verificar tu identidad"
```

---

## 9. Scripts de Prueba Automatizados

### 9.1 Test de autenticación
```python
import requests

BASE_URL = "http://localhost:8000/chat/web"

def test_auth():
    session_id = "test-auth-auto"
    
    # 1. Login por teléfono
    r1 = requests.post(BASE_URL, json={
        "session_id": session_id,
        "message": "+57 3874290099",
        "user_id": ""
    })
    assert "Sofia Gomez" in r1.json()["response"]
    
    # 2. Consulta de pagos
    r2 = requests.post(BASE_URL, json={
        "session_id": session_id,
        "message": "cuánto debo?",
        "user_id": ""
    })
    assert "Estado de Cuenta" in r2.json()["response"]
    
    print("✓ Tests pasados")

if __name__ == "__main__":
    test_auth()
```

---

## Datos de Prueba (CSV)

**Usuario existente:** Sofia Gomez
- Teléfono: +57 3874290099
- Correo: sofia.gomez501@mail.com
- Contraseña: Tv8AyD9c
- Colegio: Instituto Central
- Tiene hermano: SI