# RUST-AUTHENTICATION

RUST-AUTH2 is a Rust-based authentication system designed to provide secure and efficient user authentication for your applications.

## Features

- Secure user authentication
- Token-based authentication (e.g., JWT)
- Password hashing and validation
- Easy integration with Rust projects
- Lightweight and fast

## Installation

1. Clone the repository:
    ```bash
    git clone https://github.com/your-username/RUST-AUTH2.git
    ```
2. Navigate to the project directory:
    ```bash
    cd RUST-AUTH2
    ```
3. Build the project:
    ```bash
    cargo build
    ```

## Usage

1. Add the library to your Rust project:
    ```toml
    [dependencies]
    rust-auth2 = { path = "/path/to/RUST-AUTH2" }
    ```
2. Import and use the authentication module in your code:
    ```rust
    use rust_auth2::auth;

    fn main() {
         let token = auth::generate_token("user_id");
         println!("Generated Token: {}", token);
    }
    ```

## Contributing

Contributions are welcome! Please fork the repository and submit a pull request with your changes.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

## Usage - use you designed email and password
curl http://localhost:8000/login -d '{"email": "user@userland.com", "pw": "1234"}' -H 'Content-Type: application/json'