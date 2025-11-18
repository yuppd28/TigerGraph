# TigerGraph
#  Графова база даних авіаційної системи — TigerGraph
## Клюшніченко Дарина ІТ
Цей репозиторій містить реалізацію графової моделі авіаційної системи бронювання, створеної у **TigerGraph**.  
Проєкт демонструє побудову схеми графа на основі ER-моделі, створення типів вершин і ребер, завантаження даних через CSV-файли та подальшу візуалізацію.

---

##  Структура проєкту

У системі моделюються такі сутності:

### **Вершини (Vertices)**
- Airline (Авіакомпанія)  
- Aircraft (Літак)  
- Flight (Рейс)  
- AirportArrival (Аеропорт прибуття)  
- AirportDeparture (Аеропорт відправлення)  
- Passenger (Пасажир)  
- Booking (Бронювання)  
- BookingAgency (Агенція бронювання)

### **Ребра (Edges)**
- OwnsAircraft — Airline → Aircraft  
- OperatesFlight — Airline → Flight  
- DepartsFrom — Flight → AirportDeparture  
- ArrivesTo — Flight → AirportArrival  
- PassengerBooking — Passenger → Booking  
- AgencyBooking — BookingAgency → Booking  
- BookingFlight — Booking → Flight  

---

##  ER-модель

Граф базується на наступній ER-діаграмі:

<img width="789" height="601" alt="image" src="https://github.com/user-attachments/assets/ee951b3e-2210-4f0c-a04d-dd93ff59fc9e" />

---

##  Схема графа в TigerGraph

У TigerGraph були створені всі типи вершин та ребер відповідно до ER-моделі.

### **Скріншот схеми графа:**

<img width="1280" height="709" alt="image" src="https://github.com/user-attachments/assets/defbec9e-979e-4537-97a9-c528c5f9efc8" />


---

##  CSV-файли

Для кожного типу вершини та ребра підготовлено окремий CSV-файл.

### **Файли вершин:**
- `Airline.csv`
- `Aircraft.csv`
- `Flight.csv`
- `Airport.csv`
- `Passenger.csv`
- `Booking.csv`
- `BookingAgency.csv`

### **Файли ребер:**
- `OwnsAircraft.csv`
- `OperatesFlight.csv`
- `DepartsFrom.csv`
- `ArrivesTo.csv`
- `PassengerBooking.csv`
- `AgencyBooking.csv`
- `BookingFlight.csv`

---

##  Завантаження даних у TigerGraph

Завантаження виконувалося через меню **Load Data → Local File**.

### **Список успішно завантажених файлів:**

<img width="1280" height="356" alt="image" src="https://github.com/user-attachments/assets/13b95a59-7702-45be-9faa-806565491d50" />


### **Конфігурація джерела:**

<img width="664" height="917" alt="image" src="https://github.com/user-attachments/assets/966e180a-3964-4a5d-8277-8a5544dae8ef" />


### **Мапінг ребра (приклад AgencyBooking):**

<img width="1280" height="662" alt="image" src="https://github.com/user-attachments/assets/ed203efc-2c13-452d-8d3b-513aa6f2206e" />


---

##  Візуалізація графа (Explore Graph)

Після завантаження даних виконано пошук вершин та розгортання сусідніх елементів.

### **Приклад меню “Explore Neighbors”:**

<img width="1280" height="732" alt="image" src="https://github.com/user-attachments/assets/e44a93b5-de34-4f22-bf6e-9e17c164d692" />


---

##  Результати

- Побудовано графову модель авіаційної системи згідно з ER-діаграмою.  
- Створено всі типи вершин та ребер.  
- Дані успішно завантажені з CSV-файлів.  
- В Explore Graph підтверджено правильність зв’язків між сутностями.  

Отриманий граф можна використовувати для аналітики, pathfinding, рекомендацій та складних запитів у TigerGraph.

---

