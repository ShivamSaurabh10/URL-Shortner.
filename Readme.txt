# 🔗 URL Shortener

A simple and efficient URL Shortener application that converts long URLs into short, shareable links. This project demonstrates backend development, database handling, and REST API design using Java and Spring Boot.

---

## 🚀 Features

- Shorten long URLs into compact links  
- Redirect short URLs to original URLs  
- Unique ID generation for each URL  
- RESTful API support  
- Scalable and efficient design  
- Input validation and error handling  

---

## 🛠️ Tech Stack

- **Backend:** Java, Spring Boot  
- **Database:** MySQL / MongoDB  
- **Build Tool:** Maven  
- **API Testing:** Postman  

---

## 📂 Project Structure

```
url-shortener/
│── src/
│   ├── controller/
│   ├── service/
│   ├── repository/
│   ├── model/
│── resources/
│── pom.xml
│── README.md
```

---

## ⚙️ Installation & Setup

1. Clone the repository:
```bash
git clone https://github.com/your-username/url-shortener.git
```

2. Navigate to project directory:
```bash
cd url-shortener
```

3. Configure database in `application.properties`

4. Run the application:
```bash
mvn spring-boot:run
```

---

## 🔗 API Endpoints

### 1. Shorten URL
**POST** `/api/shorten`

**Request Body:**
```json
{
  "longUrl": "https://example.com/very-long-url"
}
```

**Response:**
```json
{
  "shortUrl": "http://localhost:8080/abc123"
}
```

---

### 2. Redirect URL
**GET** `/{shortCode}`

➡️ Redirects to the original long URL

---

## 🧠 How It Works

1. User submits a long URL  
2. System generates a unique short code (using hashing or encoding)  
3. Stores mapping in database  
4. When short URL is accessed → redirects to original URL  

---

## 📌 Future Enhancements

- User authentication & dashboard  
- Custom short URLs  
- Click analytics (tracking visits)  
- Link expiration feature  
- Rate limiting & security improvements  

---

## 🤝 Contributing

Contributions are welcome! Feel free to fork this repository and submit a pull request.

---

## 📄 License

This project is licensed under the MIT License.

---

## ⭐ Acknowledgements

Inspired by popular URL shortening services like Bitly. Built for learning and backend practice.
