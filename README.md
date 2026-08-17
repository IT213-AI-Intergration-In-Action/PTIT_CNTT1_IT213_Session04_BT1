# Giải thích cơ chế nạp profile động của Spring Boot

Spring Boot cung cấp một cơ chế vô cùng mạnh mẽ và linh hoạt để quản lý cấu hình thông qua **Profiles**. Cơ chế này cho phép chúng ta định nghĩa các tập hợp cấu hình riêng biệt cho từng môi trường (ví dụ: `local`, `dev`, `test`, `prod`...) hoặc từng mục đích cụ thể (ví dụ: dùng local LLM hay Cloud LLM) mà không cần phải thay đổi mã nguồn.

Dưới đây là cách Spring Boot hoạt động khi thay đổi tham số `--spring.profiles.active`:

### 1. Cách Spring Boot tự động nạp cấu hình

*   **Tệp cấu hình mặc định:** Spring Boot luôn tải cấu hình từ tệp `application.properties` (hoặc `application.yml`) đầu tiên. Tệp này chứa các cấu hình chung áp dụng cho mọi trường hợp.
*   **Tệp cấu hình theo Profile:** Khi một profile cụ thể được kích hoạt (ví dụ: thông qua tham số dòng lệnh `--spring.profiles.active=cloud`), Spring Boot sẽ tự động tìm kiếm và tải thêm tệp cấu hình có định dạng `application-{profile}.properties` (ở đây là `application-cloud.properties`).
*   **Ghi đè thuộc tính (Override):** Các thuộc tính được định nghĩa trong `application-{profile}.properties` sẽ được ưu tiên hơn và ghi đè lên các thuộc tính cùng tên có trong `application.properties`. Điều này giúp chúng ta dễ dàng thay thế cấu hình chung bằng cấu hình đặc thù của môi trường.

### 2. Khởi tạo Bean dựa trên Profile

Spring Boot kết hợp Profile với Annotation `@Profile` để quyết định xem một Bean cụ thể có nên được khởi tạo và đưa vào Application Context hay không.

Trong dự án này, ở lớp `AiModelConfiguration`, chúng ta có 2 lớp cấu hình nội bộ (nested configuration classes):
*   `@Profile("local") public static class LocalChatModelConfiguration`: Cấu hình này chỉ được kích hoạt nếu profile `local` đang hoạt động. Khi đó, Bean `ChatModel` kết nối với **Ollama** sẽ được tạo.
*   `@Profile("cloud") public static class CloudChatModelConfiguration`: Cấu hình này chỉ được kích hoạt nếu profile `cloud` đang hoạt động. Khi đó, Bean `ChatModel` kết nối với **OpenRouter/OpenAI** sẽ được tạo.

**Quy trình diễn ra như sau:**
1.  Khi khởi chạy ứng dụng, ví dụ với tham số `--spring.profiles.active=cloud`.
2.  Spring Boot nạp `application.properties` và sau đó nạp `application-cloud.properties`.
3.  Khi quét các component và bean (Component Scanning), Spring Boot duyệt qua lớp `AiModelConfiguration`.
4.  Nó thấy `@Profile("local")` không khớp với profile hiện tại đang active (`cloud`), nên toàn bộ Bean định nghĩa bên trong `LocalChatModelConfiguration` sẽ bị bỏ qua.
5.  Nó thấy `@Profile("cloud")` khớp với profile hiện tại. Nó sẽ xử lý lớp `CloudChatModelConfiguration`, đọc các giá trị từ file cấu hình (như URL, API Key, Model) thông qua `@Value` và gọi phương thức `@Bean` để khởi tạo đối tượng `ChatModel` của OpenAI.
6.  Kết quả là trong ứng dụng lúc này chỉ có đúng 1 Bean `ChatModel` (là bản cloud), và bất kỳ nơi nào `@Autowired` `ChatModel` đều sẽ nhận được kết nối tới OpenRouter.

Sự kết hợp giữa tệp `properties` đặc thù và annotation `@Profile` giúp mã nguồn trở nên sạch sẽ, dễ bảo trì và dễ dàng chuyển đổi qua lại giữa các môi trường chỉ bằng một tham số khi khởi chạy.
