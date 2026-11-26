# Hotel Booking Application
 
A full-stack hotel room booking system. Guests can browse rooms, search availability by date and room type, book a stay and look up bookings by confirmation code. Admins can manage rooms, bookings and users. The React frontend talks to a Spring Boot REST API secured with JWT, backed by MySQL, with room photos stored on Cloudinary.
 
## Features
 
**Guests**
- Browse all rooms and search available rooms by check-in date, check-out date and room type
- Register, log in and manage a profile
- Book a room and view booking history
- Find a booking with its confirmation code and cancel it
**Admins**
- Add, edit and delete rooms (with photo upload)
- View, edit and cancel all bookings
- View and delete users
**General**
- JWT authentication with `USER` and `ADMIN` roles
- Role-based route protection on the frontend and method-level security on the backend
- BCrypt password hashing
## Tech Stack
 
| Layer    | Technology                                                                            |
|----------|---------------------------------------------------------------------------------------|
| Frontend | React 18, Create React App, React Router 6, Axios, react-datepicker                   |
| Backend  | Java 21, Spring Boot, Spring Web, Spring Security, Spring Data JPA, Lombok, Maven     |
| Auth     | JWT (jjwt), BCrypt                                                                    |
| Database | MySQL                                                                                 |
| Images   | Cloudinary (an AWS S3 service class exists but is currently disabled)                 |
 
## Project Structure
 
```
Hotel-booking-Application/
├── backend/
│   └── src/main/java/com/api/
│       ├── HotelApplication.java
│       ├── controller/      # Auth, User, Room, Booking controllers
│       ├── service/         # business logic (impl/), Cloudinary and S3 services
│       ├── entity/          # User, Room, Booking (JPA)
│       ├── repo/            # Spring Data repositories
│       ├── dto/             # Response, UserDTO, RoomDTO, BookingDTO, LoginRequest
│       ├── security/        # SecurityConfig, JWTAuthFilter, CorsConfig
│       ├── utils/           # JWTUtils, CloudinaryConfig, Utils
│       └── exception/
└── frontend/
    └── src/
        ├── component/
        │   ├── admin/            # manage rooms and bookings
        │   ├── auth/             # login, register
        │   ├── booking_rooms/    # room list, details, find booking
        │   ├── common/           # navbar, footer, search, pagination
        │   ├── home/
        │   └── profile/
        └── service/              # ApiService.js, guard.js (route protection)
```
 
## Prerequisites
 
- JDK 21+
- Node.js 18+ and npm
- MySQL 8+
- A free [Cloudinary](https://cloudinary.com/) account for room photos
## Getting Started
 
### 1. Clone
 
```bash
git clone https://github.com/Ankit-Kumar-71/Hotel-booking-Application.git
cd Hotel-booking-Application
```
 
### 2. Create the database
 
```sql
CREATE DATABASE hotel_db;
```
 
### 3. Configure the backend
 
The repository does not include an `application.properties` file, so create `backend/src/main/resources/application.properties`:
 
```properties
server.port=4040
 
spring.datasource.url=jdbc:mysql://localhost:3306/hotel_db
spring.datasource.username=your-db-user
spring.datasource.password=your-db-password
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```
 
The frontend calls `http://localhost:4040`, so keep the port at 4040 unless you also change `BASE_URL` in `frontend/src/service/ApiService.js`.
 
### 4. Set up secrets (important)
 
At the time of writing, the Cloudinary credentials (`CloudinaryConfig.java`) and the JWT signing key (`JWTUtils.java`) are hard-coded in the source. Before deploying or sharing this project:
 
1. Rotate your Cloudinary API secret in the Cloudinary dashboard.
2. Move the Cloudinary values and the JWT secret into `application.properties` or environment variables and read them with `@Value`.
3. Generate a new random JWT secret (a Base64-encoded key of at least 32 bytes).
4. Never commit real credentials to version control.
### 5. Run the backend
 
```bash
cd backend
./mvnw spring-boot:run        # Windows: mvnw.cmd spring-boot:run
```
 
### 6. Run the frontend
 
```bash
cd frontend
npm install
npm start
```
 
Open `http://localhost:3000`. The backend only allows CORS requests from this origin (see `CorsConfig`).
 
### 7. Create an admin user
 
Registration creates a normal user. To get admin access, register an account and then change its `role` column to `ADMIN` in the `users` table:
 
```sql
UPDATE users SET role = 'ADMIN' WHERE email = 'you@example.com';
```
 
Then log in again so you receive a new token.
 
## API Reference
 
Base URL: `http://localhost:4040`. Send the JWT as `Authorization: Bearer <token>` on protected requests.
 
### Auth
 
| Method | Endpoint          | Description        |
|--------|-------------------|--------------------|
| POST   | `/auth/register`  | Register a user    |
| POST   | `/auth/login`     | Log in, returns JWT|
 
### Rooms
 
| Method | Endpoint                                      | Access | Description                                                |
|--------|-----------------------------------------------|--------|------------------------------------------------------------|
| GET    | `/rooms/all`                                  | Public | List all rooms                                             |
| GET    | `/rooms/types`                                | Public | List room types                                            |
| GET    | `/rooms/room-by-id/{roomId}`                  | Public | Get one room                                               |
| GET    | `/rooms/all-available-rooms`                  | Public | List currently available rooms                             |
| GET    | `/rooms/available-rooms-by-date-and-type`     | Public | Query: `checkInDate`, `checkOutDate` (ISO date), `roomType`|
| POST   | `/rooms/add`                                  | Admin  | Multipart: `photo`, `roomType`, `roomPrice`, `roomDescription` |
| PUT    | `/rooms/update/{roomId}`                      | Admin  | Multipart, same fields (all optional)                      |
| DELETE | `/rooms/delete/{roomId}`                      | Admin  | Delete a room                                              |
 
### Bookings
 
| Method | Endpoint                                            | Access        | Description                    |
|--------|-----------------------------------------------------|---------------|--------------------------------|
| POST   | `/bookings/book-room/{roomId}/{userId}`             | User / Admin  | Book a room                    |
| GET    | `/bookings/all`                                     | Admin         | List all bookings              |
| GET    | `/bookings/get-by-confirmation-code/{code}`         | Public        | Find a booking by its code     |
| DELETE | `/bookings/cancel/{bookingId}`                      | User / Admin  | Cancel a booking               |
 
Example booking request body:
 
```json
{
  "checkInDate": "2026-12-20",
  "checkOutDate": "2026-12-24",
  "numOfAdults": 2,
  "numOfChildren": 1
}
```
 
### Users
 
| Method | Endpoint                              | Access     | Description                |
|--------|---------------------------------------|------------|----------------------------|
| GET    | `/users/all`                          | Admin      | List all users             |
| GET    | `/users/get-by-id/{userId}`           | Logged in  | Get a user                 |
| DELETE | `/users/delete/{userId}`              | Admin      | Delete a user              |
| GET    | `/users/get-logged-in-profile-info`   | Logged in  | Current user's profile     |
| GET    | `/users/get-user-bookings/{userId}`   | Logged in  | A user's booking history   |
 
## Frontend Routes
 
| Path                              | Access  | Page                  |
|-----------------------------------|---------|-----------------------|
| `/home`                           | Public  | Home                  |
| `/login`, `/register`             | Public  | Authentication        |
| `/rooms`                          | Public  | Browse and search rooms |
| `/find-booking`                   | Public  | Look up a booking     |
| `/room-details-book/:roomId`      | Logged in | Room details and booking |
| `/profile`, `/edit-profile`       | Logged in | Profile             |
| `/admin`                          | Admin   | Admin dashboard       |
| `/admin/manage-rooms`, `/admin/add-room`, `/admin/edit-room/:roomId` | Admin | Room management |
| `/admin/manage-bookings`, `/admin/edit-booking/:bookingCode`         | Admin | Booking management |
 
## Known Issues
 
- Hard-coded Cloudinary credentials and JWT secret (see "Set up secrets" above).
- The JWT expiry constant is `1000 * 60 * 24 * 7`, which is about 10 minutes, not 7 days. It should be `1000 * 60 * 60 * 24 * 7`.
- `SecurityConfig` permits all requests to `/rooms/**` and `/bookings/**`. Admin actions are protected only by `@PreAuthorize`, and booking endpoints take `userId` from the URL, so review them for access control.
- Room creation validation checks `roomType` twice and never checks `roomPrice`.
- API URL and CORS origin are hard-coded for local development.
## Scripts
 
**Frontend** (`frontend/`)
 
| Command         | Description              |
|-----------------|--------------------------|
| `npm start`     | Start the dev server     |
| `npm run build` | Production build         |
| `npm test`      | Run tests                |
 
**Backend** (`backend/`)
 
| Command                  | Description    |
|--------------------------|----------------|
| `./mvnw spring-boot:run` | Run the API    |
| `./mvnw test`            | Run tests      |
| `./mvnw clean package`   | Build the JAR  |
 
## License
 
No license specified yet. Add one (for example MIT) before sharing the project publicly.
 
