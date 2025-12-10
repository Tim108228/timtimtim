# timtimtim

    self.avito_client_id = "h4nZK9fvBMgj9ysiNTDc"
    self.avito_client_secret = "Znz55kNJN81gbehVzFjJeU__YkyxPlks3en5ClbG"
    
    # URLs
    self.giga_auth_url = "https://ngw.devices.sberbank.ru:9443/api/v2/oauth"
    self.giga_api_url = "https://gigachat.devices.sberbank.ru/api/v1"
    self.avito_auth_url = "https://api.avito.ru/token"
    self.avito_api_url = "https://api.avito.ru"
    
    # Токены
    self.giga_token = None
    self.giga_token_expires = 0
    self.avito_token = None
    self.avito_token_expires = 0
    
    # Контекст диалогов
    self.conversations = {}

# ==================== AVITO AUTH ====================

def get_avito_token(self):
    """Получение access_token для Avito API"""
    print(f"[{datetime.now()}] 🔑 Получаем токен Avito...")
    
    credentials = f"{self.avito_client_id}:{self.avito_client_secret}"
    auth_key = base64.b64encode(credentials.encode()).decode()
    
    headers = {
        "Authorization": f"Basic {auth_key}",
        "Content-Type": "application/x-www-form-urlencoded"
    }
    
    data = {"grant_type": "client_credentials"}
    
    try:
        response = requests.post(
            self.avito_auth_url,
            headers=headers,
            data=data,
            timeout=10
        )
        
        print(f"   Статус: {response.status_code}")
        
        if response.status_code == 200:
            token_data = response.json()
            self.avito_token = token_data["access_token"]
            self.avito_token_expires = time.time() + token_data["expires_in"] - 300
            
            print(f"   ✅ Токен Avito получен: {self.avito_token[:30]}...")
            print(f"   Действует: {token_data['expires_in']} секунд")
            return True
        else:
            print(f"   ❌ Ошибка: {response.status_code}")
            print(f"   Ответ: {response.text}")
            return False
            
    except Exception as e:
        print(f"   ❌ Исключение: {e}")
        return False

def _refresh_avito_token_if_needed(self):
    if not self.avito_token or time.time() > self.avito_token_expires:
        return self.get_avito_token()
    return True

# ==================== GIGACHAT AUTH ====================

def get_gigachat_token(self):
    print(f"[{datetime.now()}] 🔑 Получаем токен GigaChat...")
    
    credentials = f"{self.giga_client_id}:{self.giga_client_secret}"
    auth_key = base64.b64encode(credentials.encode()).decode()
    
    headers = {
        "Content-Type": "application/x-www-form-urlencoded",
        "Accept": "application/json",
        "RqUID": str(uuid.uuid4()),
        "Authorization": f"Basic {auth_key}"
    }
    data = {"scope": "GIGACHAT_API_PERS"}
    
    try:
        response = requests.post(self.giga_auth_url, headers=headers, data=data, verify=False)
        
        if response.status_code == 200:
            token_data = response.json()
            self.giga_token = token_data["access_token"]
            self.giga_token_expires = token_data["expires_at"] / 1000 - 300
            
            print(f"   ✅ Токен GigaChat получен")
            return True
        else:
            print(f"   ❌ Ошибка: {response.status_code} - {response.text}")
            return False
            
    except Exception as e:
        print(f"   ❌ Исключение: {e}")
        return False

def _refresh_gigachat_token_if_needed(self):
    if not self.giga_token or time.time() > self.giga_token_expires:
        return self.get_gigachat_token()
    return True

# ==================== ПРАВИЛЬНЫЕ AVITO ENDPOINTS ====================

def get_avito_chats(self):
    """Правильный endpoint для получения чатов"""
    if not self._refresh_avito_token_if_needed():
        return []
    
    headers = {
        "Authorization": f"Bearer {self.avito_token}",
        "Content-Type": "application/json"
    }
    
    try:
        # Правильный endpoint согласно документации Avito
        response = requests.get(
            f"{self.avito_api_url}/messenger/v1/accounts/self/chats",
            headers=headers,
            timeout=10
        )
        
        print(f"[{datetime.now()}] 📨 Запрос чатов: {response.status_code}")
        
        if response.status_code == 200:
            data = response.json()
            return data.get("chats", [])
        elif response.status_code == 403:
            print(f"   ⚠️  Нет доступа к чатам. Нужны права 'messenger'")
            return []
        else:
            print(f"   ❌ Ошибка: {response.status_code} - {response.text[:200]}")
            return []
            
    except Exception as e:
        print(f"[{datetime.now()}] ❌ Исключение: {e}")
        return []

def get_chat_messages(self, chat_id):
    """Получение сообщений из чата"""
    if not self._refresh_avito_token_if_needed():
        return []
    
    headers = {
        "Authorization": f"Bearer {self.avito_token}",
        "Content-Type": "application/json"
    }
    
    try:
        response = requests.get(
            f"{self.avito_api_url}/messenger/v1/accounts/self/chats/{chat_id}/messages",
            headers=headers,
            timeout=10
        )
        
        if response.status_code == 200:
            return response.json().get("messages", [])
        else:
            print(f"[{datetime.now()}] ❌ Ошибка получения сообщений: {response.status_code}")
            return []
            
    except Exception as e:
        print(f"[{datetime.now()}] ❌ Исключение: {e}")
        return []

def send_avito_message(self, chat_id, message):
    """Отправка сообщения в чат Avito"""
    if not self._refresh_avito_token_if_needed():
        return False
    
    headers = {
        "Authorization": f"Bearer {self.avito_token}",
        "Content-Type": "application/json"
    }
    
    data = {
        "message": {
            "text": message
        }
    }
    
    try:
        response = requests.post(
            f"{self.avito_api_url}/messenger/v1/accounts/self/chats/{chat_id}/messages",
            headers=headers,
            json=data,
            timeout=10
        )
        
        if response.status_code == 200:
            print(f"[{datetime.now()}] ✅ Сообщение отправлено в чат {chat_id}")
            return True
        elif response.status_code == 403:
            print(f"[{datetime.now()}] ⚠️  Нет прав на отправку сообщений")
            return False
        else:
            print(f"[{datetime.now()}] ❌ Ошибка отправки: {response.status_code}")
            print(f"   Ответ: {response.text[:200]}")
            return False
            
    except Exception as e:
        print(f"[{datetime.now()}] ❌ Исключение: {e}")
        return False

# ==================== ДОПОЛНИТЕЛЬНЫЕ МЕТОДЫ ====================

def get_user_profile(self):
    """Получение информации о профиле пользователя"""
    if not self._refresh_avito_token_if_needed():
        return None
    
    headers = {
        "Authorization": f"Bearer {self.avito_token}",
        "Content-Type": "application/json"
    }
    
    try:
        response = requests.get(
            f"{self.avito_api_url}/core/v1/accounts/self",
            headers=headers,
            timeout=10
        )
        
        if response.status_code == 200:
            return response.json()
        else:
            print(f"[{datetime.now()}] ❌ Ошибка профиля: {response.status_code}")
            return None
            
    except Exception as e:
        print(f"[{datetime.now()}] ❌ Исключение: {e}")
        return None

def check_permissions(self):
    """Проверка доступных прав"""
    profile = self.get_user_profile()
    if profile:
        print(f"[{datetime.now()}] 👤 Профиль: {profile.get('name', 'Неизвестно')}")
        print(f"[{datetime.now()}] 🔑 Права: {profile.get('scopes', [])}")
        return profile.get('scopes', [])
    return []

# ==================== GIGACHAT METHODS ====================

def generate_response(self, user_message, context=None):
    """Генерация ответа через GigaChat"""
    if not self._refresh_gigachat_token_if_needed():
        return "Извините, сервис временно недоступен."
    
    system_prompt = """Ты - помощник продавца на Avito. Отвечай вежливо и профессионально.
