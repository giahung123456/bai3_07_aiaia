1. Phân tích các lỗi vi phạm Clean Code của mã nguồn ban đầu
   Mã nguồn ReportGenerator cũ mang đầy đủ đặc trưng của "Technical Debt" (Nợ kỹ thuật) với các lỗi nghiêm trọng sau:

Vi phạm nguyên lý đơn nhiệm (Single Responsibility Principle - SRP): Lớp ReportGenerator và phương thức gen đang ôm đồm quá nhiều trách nhiệm: vừa thực hiện I/O (đọc file dữ liệu), vừa chứa logic nghiệp vụ (lọc đơn hàng COMPLETED và tính tổng tiền amt > 100), vừa lo việc định dạng và ghi dữ liệu ra file báo cáo.

Xử lý ngoại lệ kém an toàn (Poor Exception Handling): * Hàm sử dụng throws Exception chung chung ở signature, đẩy trách nhiệm xử lý lỗi cho tầng gọi nó.

Không có cơ chế phòng vệ chống sập: Nếu một dòng trong file bị lỗi định dạng số ở cột số tiền (p[1]), Double.parseDouble(p[1]) sẽ ném ra NumberFormatException làm sập toàn bộ tiến trình xuất báo cáo của các đơn hàng phía sau.

Quản lý tài nguyên thô sơ: Gọi r.close() và w.close() thủ công. Nếu có ngoại lệ xảy ra ở giữa, các stream này sẽ không được đóng, gây rò rỉ tài nguyên hệ thống (Resource Leak).

Đặt tên biến tối nghĩa (Bad Naming Conventions): Các biến viết tắt vô nghĩa như f, out, r, l, t, p làm code cực kỳ khó đọc, khó bảo trì và không có khả năng tự giải nghĩa (Self-documenting).

Sử dụng Magic Strings và cấu trúc lồng nhau (Arrow Anti-pattern): Các giá trị như "COMPLETED" hay hạn mức số tiền 100 bị hardcode trực tiếp vào mã nguồn. Vòng lặp while chứa if chứa if tạo ra cấu trúc lồng nhau sâu, giảm độ dễ đọc (Readability).

Lạm dụng dòng lệnh Console (Bad Logging Practice): Sử dụng System.out.println() để thông báo trạng thái. Đây là anti-pattern trong các ứng dụng doanh nghiệp vì nó không có cơ chế quản lý mức độ log (Log level), không ghi nhận timestamp, thread và gây chậm hệ thống do tính chất đồng bộ (Synchronous).

2. Thiết kế chuỗi Prompt Cải tiến đầu ra nâng cao (Refinement Chain)
   Vòng 1: Tập trung vào tính bền vững và an toàn (Robustness)
   Prompt Vòng 1:
   "Hãy đóng vai trò là một Chuyên gia tối ưu mã nguồn Java. Tôi cần bạn cải tiến một phương thức xuất báo cáo cũ để nâng cao khả năng chịu lỗi và an toàn tài nguyên hệ thống.

Mã nguồn hiện tại:
[Chèn đoạn mã nguồn Java cũ vào đây]

Yêu cầu xử lý vòng 1:

Thay thế cơ chế đóng file thủ công bằng cú pháp Try-with-resources của Java để đảm bảo BufferedReader và PrintWriter luôn được đóng an toàn kể cả khi có lỗi xảy ra.

Loại bỏ throws Exception ở chữ ký hàm. Hãy bọc logic phân tích từng dòng trong một khối try-catch riêng biệt. Nếu gặp dòng trống, dòng thiếu cột phần tử hoặc lỗi NumberFormatException khi phân tích số tiền, hãy ghi nhận lỗi ra console và bỏ qua dòng lỗi đó để tiếp tục xử lý các dòng tiếp theo, không được phép làm sập toàn bộ tiến trình.

Thêm các điều kiện phòng vệ (Guard Clauses) để kiểm tra đầu vào f và out xem có bị null hoặc trống hay không trước khi xử lý."

Vòng 2: Tách biệt trách nhiệm và làm sạch mã nguồn (Clean Code & SRP)
Prompt Vòng 2:
"Dựa trên mã nguồn đã cải tiến ở Vòng 1, hãy tiến hành tái cấu trúc sâu (Refactoring) để đưa đoạn mã này đạt chuẩn Clean Code doanh nghiệp.

Yêu cầu xử lý vòng 2:

Áp dụng nghiêm ngặt Nguyên lý đơn nhiệm (SRP): Hãy tách lớp ReportGenerator thành các phương thức private riêng biệt hoặc các lớp hỗ trợ độc lập tương ứng với 3 nhiệm vụ:

Nhiệm vụ 1: Đọc dữ liệu từ file nguồn và phân tích thành danh sách các đối tượng dữ liệu thô.

Nhiệm vụ 2: Xử lý logic nghiệp vụ (lọc các đơn hàng trạng thái hoàn thành và có số tiền hợp lệ, tính tổng tiền).

Nhiệm vụ 3: Định dạng kết quả và ghi ra file báo cáo đầu ra.

Thực hiện đổi tên toàn bộ các biến, tham số và phương thức theo quy ước camelCase, sử dụng các danh từ/động từ tiếng Anh rõ nghĩa (Ví dụ: thay f bằng inputFilePath, t bằng totalAmount, l bằng line, p bằng tokens...).

Tạo một cấu trúc dữ liệu nội bộ (ví dụ: một Java Record hoặc một Class tĩnh Order) để đóng gói dữ liệu của mỗi dòng sau khi parse, tránh việc truyền mảng chuỗi String[] thô giữa các hàm."

Vòng 3: Hiện đại hóa kiến trúc, Logging và Cấu hình hóa (Logging & Context Tuning)
Prompt Vòng 3:
"Đây là bước hoàn thiện cuối cùng. Dựa trên mã nguồn sạch thu được từ Vòng 2, hãy áp dụng các công nghệ Java hiện đại và tích hợp hệ thống vào dự án Spring Boot/Enterprise.

Yêu cầu xử lý vòng 3:

Tích hợp thư viện Lombok: Sử dụng Annotation @Slf4j trên lớp để thay thế hoàn toàn các lệnh System.out.println() hoặc System.err.println(). Sử dụng log.info() cho luồng chạy thành công và log.error() kèm theo stack trace khi bắt được ngoại lệ.

Loại bỏ hoàn toàn việc hardcode giá trị. Hãy trích xuất chuỗi trạng thái mục tiêu ("COMPLETED") và hạn mức số tiền tối thiểu (100) thành các hằng số (private static final) có tên gọi rõ ràng ở đầu file, hoặc cho phép cấu hình truyền vào qua Constructor của lớp.

Sử dụng các tính năng hiện đại của Java 8+ (Stream API, Lambdas) ở các bước xử lý/lọc dữ liệu (nếu nó giúp code ngắn gọn và dễ hiểu hơn) nhưng vẫn phải đảm bảo việc bắt ngoại lệ tường minh cho từng dòng lỗi như đã thiết lập ở Vòng 1."

3. Mã nguồn Java hoàn chỉnh sau tối ưu (Chuẩn Doanh nghiệp)
   Dưới đây là thành phẩm mã nguồn Java 17 đã được tinh chỉnh toàn diện qua 3 vòng cải tiến, tích hợp Lombok, SLF4J, Java Record và tuân thủ tuyệt đối các nguyên lý Clean Code.

Java
import lombok.extern.slf4j.Slf4j;
import java.io.*;
import java.util.*;
import java.util.stream.Collectors;

/**
* Hệ thống xuất báo cáo đơn hàng chuẩn doanh nghiệp.
* Đã được refactor tuân thủ nguyên lý SRP, an toàn tài nguyên và tích hợp bộ ghi vết dữ liệu.
  */
  @Slf4j
  public class ReportGenerator {

  // Trích xuất cấu hình biến cấu trúc/nghiệp vụ tránh hiện tượng Hardcode
  private static final String TARGET_STATUS = "COMPLETED";
  private static final double MINIMUM_AMOUNT_THRESHOLD = 100.0;
  private static final String CSV_DELIMITER = ",";

  /**
    * Định nghĩa cấu trúc dữ liệu Đơn hàng cục bộ bằng Java Record (Java 14+)
    * Giúp tối giản hóa mã nguồn và đảm bảo tính bất biến (Immutability).
      */
      private record Order(String id, double amount, String status) {}

  /**
    * Phương thức điều phối chính (Facade method) thực hiện quy trình xuất báo cáo.
    *
    * @param inputFilePath  Đường dẫn tới file chứa dữ liệu đơn hàng đầu vào.
    * @param outputFilePath Đường dẫn file báo cáo đầu ra cần kết xuất.
      */
      public void generateReport(String inputFilePath, String outputFilePath) {
      // Kiểm duyệt điều kiện biên đầu vào (Guard Clauses)
      if (inputFilePath == null || inputFilePath.isBlank()) {
      throw new IllegalArgumentException("Đường dẫn file đầu vào không được để trống.");
      }
      if (outputFilePath == null || outputFilePath.isBlank()) {
      throw new IllegalArgumentException("Đường dẫn file đầu ra không được để trống.");
      }

      log.info("Bắt đầu tiến trình xử lý báo cáo từ file: {}", inputFilePath);

      // Bước 1: Đọc và phân tích dữ liệu thô từ file nguồn
      List<Order> allOrders = readOrdersFromFile(inputFilePath);

      // Bước 2: Xử lý logic nghiệp vụ (Lọc dữ liệu và tính toán tổng số)
      List<Order> filteredOrders = filterHighValueCompletedOrders(allOrders);
      double totalAmount = calculateTotalAmount(filteredOrders);

      // Bước 3: Định dạng dữ liệu và xuất file báo cáo
      writeReportToFile(outputFilePath, filteredOrders, totalAmount);

      log.info("Tiến trình hoàn tất. Báo cáo đã được xuất thành công ra file: {}", outputFilePath);
      }

  /**
    * Trách nhiệm 1: Đọc file và phân tích cú pháp chuỗi thành thực thể Java (Parsing).
      */
      private List<Order> readOrdersFromFile(String inputFilePath) {
      List<Order> orders = new ArrayList<>();

      // Sử dụng Try-with-resources để tự động giải phóng tài nguyên I/O an toàn
      try (BufferedReader reader = new BufferedReader(new FileReader(inputFilePath))) {
      String line;
      int lineNumber = 0;

           while ((line = reader.readLine()) != null) {
               lineNumber++;
               if (line.isBlank()) {
                   continue; // Bỏ qua dòng trống
               }

               try {
                   Order order = parseLineToOrder(line);
                   orders.add(order);
               } catch (Exception e) {
                   // Phòng vệ chủ động: Ghi log dòng lỗi và tiếp tục xử lý hệ thống, không làm sập luồng
                   log.error("Bỏ qua dòng số {} do lỗi định dạng dữ liệu thô. Nội dung dòng: [{}]. Chi tiết: {}", 
                           lineNumber, line, e.getMessage());
               }
           }
      } catch (FileNotFoundException e) {
      log.error("Không tìm thấy file dữ liệu đầu vào: {}", inputFilePath, e);
      throw new UncheckedIOException("Lỗi hệ thống: File nguồn không tồn tại", e);
      } catch (IOException e) {
      log.error("Lỗi I/O nghiêm trọng khi đang đọc file: {}", inputFilePath, e);
      throw new UncheckedIOException(e);
      }

      return orders;
      }

  /**
    * Phân tích một dòng văn bản CSV thành đối tượng Order.
      */
      private Order parseLineToOrder(String line) {
      String[] tokens = line.split(CSV_DELIMITER);
      if (tokens.length < 3) {
      throw new IllegalArgumentException("Dòng dữ liệu thiếu cột thông tin cần thiết.");
      }

      String orderId = tokens[0].trim();
      double amount = Double.parseDouble(tokens[1].trim()); // Có thể ném ra NumberFormatException
      String status = tokens[2].trim();

      if (orderId.isEmpty()) {
      throw new IllegalArgumentException("Mã đơn hàng (Order ID) không được rỗng.");
      }

      return new Order(orderId, amount, status);
      }

  /**
    * Trách nhiệm 2.1: Lọc danh sách đơn hàng thỏa mãn điều kiện nghiệp vụ.
      */
      private List<Order> filterHighValueCompletedOrders(List<Order> orders) {
      return orders.stream()
      .filter(order -> TARGET_STATUS.equalsIgnoreCase(order.status()))
      .filter(order -> order.amount() > MINIMUM_AMOUNT_THRESHOLD)
      .collect(Collectors.toList());
      }

  /**
    * Trách nhiệm 2.2: Tính tổng doanh thu từ danh sách đơn hàng đã lọc.
      */
      private double calculateTotalAmount(List<Order> orders) {
      return orders.stream()
      .mapToDouble(Order::amount)
      .sum();
      }

  /**
    * Trách nhiệm 3: Kết xuất định dạng và ghi tệp báo cáo đầu ra.
      */
      private void writeReportToFile(String outputFilePath, List<Order> filteredOrders, double totalAmount) {
      try (PrintWriter writer = new PrintWriter(new FileWriter(outputFilePath))) {
      // Ghi phần tổng hợp dữ liệu
      writer.printf("Total: %.2f%n", totalAmount);

           // Ghi danh sách chi tiết các mã đơn hàng
           for (Order order : filteredOrders) {
               writer.printf("Order ID: %s%n", order.id());
           }
           
           writer.flush(); // Đảm bảo toàn bộ dữ liệu từ bộ đệm được đẩy xuống đĩa cứng
      } catch (IOException e) {
      log.error("Lỗi nghiêm trọng không thể ghi dữ liệu báo cáo ra file: {}", outputFilePath, e);
      throw new UncheckedIOException("Không thể khởi tạo hoặc ghi tệp báo cáo kết quả.", e);
      }
      }
      }