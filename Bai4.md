# Bài 4: Phân tích & Lựa chọn (Prompt học kiến thức kỹ thuật nâng cao)

## 1. Đáp án lựa chọn
**Phương án B** là phương án tối ưu nhất.

## 2. Phân tích chi tiết phương án B
Phương án B tuân thủ xuất sắc các nguyên tắc sử dụng Prompt để học hỏi kỹ thuật (Learning & Understanding):
- **Role-playing:** Gắn vai "System Architect giàu kinh nghiệm sư phạm", giúp ngữ điệu AI giải thích sẽ dễ hiểu, mô phạm và có tính cấu trúc thay vì trả về document khô khan.
- **Level-based Explanation (Giải thích đa cấp độ):** Khái niệm AOP rất trừu tượng. Việc yêu cầu giải thích qua 2 cấp độ (ẩn dụ thực tế cho người mới và thuật ngữ cho chuyên gia) giúp người học từ từ tiếp thu bức tranh tổng thể rồi mới đi sâu vào kỹ thuật.
- **Comparative Analysis (So sánh khái niệm):** Yêu cầu so sánh AOP với OOP. Đây là kỹ thuật học hiệu quả vì nó neo khái niệm mới (AOP) vào một khái niệm đã quen thuộc (OOP), giúp người đọc hiểu vì sao sinh ra AOP để bù đắp điểm yếu của OOP.
- **Practical Examples (Ví dụ thực tiễn):** Chỉ định rõ cần viết đoạn code ngắn gọn và có chú thích, gắn với một nghiệp vụ thực tế là "ghi log" giúp lập trình viên áp dụng được ngay vào dự án hiện tại.

## 3. Phân tích lý do loại trừ các phương án còn lại
- **Phương án A:** Prompt dạng Zero-shot, quá chung chung. AI sẽ nôn ra một mớ định nghĩa học thuật lấy từ tài liệu của Spring, rất khó hiểu đối với người chưa từng tiếp xúc. Ví dụ có thể quá dài và rườm rà.
- **Phương án C:** Task-oriented (chỉ tập trung giao việc). Prompt này bỏ qua mục tiêu "hiểu khái niệm". AI sẽ chỉ phun ra một đoạn code để chạy và cách sửa file `pom.xml`, hệ quả là người lập trình viên copy/paste code vào dự án cho chạy được nhưng thực sự vẫn không hiểu Aspect là gì và tại sao lại dùng nó.

## 4. Mã nguồn Java ví dụ Aspect ghi log (Do AI sinh ra từ Prompt B)

```java
import lombok.extern.slf4j.Slf4j;
import org.aspectj.lang.ProceedingJoinPoint;
import org.aspectj.lang.annotation.Around;
import org.aspectj.lang.annotation.Aspect;
import org.aspectj.lang.annotation.Pointcut;
import org.springframework.stereotype.Component;

@Aspect // Đánh dấu lớp này là một Khía cạnh (Aspect) - Giống như trạm kiểm soát giao thông
@Component // Để Spring quản lý vòng đời của Bean này
@Slf4j
public class LoggingAspect {

    // Pointcut: Xác định "nơi nào" trạm kiểm soát sẽ được đặt.
    // Ở đây cấu hình trạm kiểm soát đứng chặn ở tất cả các phương thức bên trong package 'service'.
    @Pointcut("within(com.example.project.service..*)")
    public void serviceMethods() {
        // Method rỗng dùng để định nghĩa tên cho Pointcut
    }

    // Advice: Xác định "hành động gì" sẽ diễn ra tại trạm kiểm soát.
    // @Around cho phép chặn trước, trong và sau khi phương thức (JoinPoint) thực thi.
    @Around("serviceMethods()")
    public Object logExecutionTime(ProceedingJoinPoint joinPoint) throws Throwable {
        long start = System.currentTimeMillis();
        
        // Lấy tên phương thức đang bị chặn
        String methodName = joinPoint.getSignature().toShortString();
        log.info("▶ Bắt đầu thực thi: {}", methodName);

        Object proceed;
        try {
            // Cho phép phương thức gốc tiếp tục chạy (Giống như mở barie trạm kiểm soát)
            proceed = joinPoint.proceed();
        } catch (Throwable e) {
            log.error("✖ Phương thức {} gặp lỗi: {}", methodName, e.getMessage());
            throw e; // Ném lỗi ra ngoài để tầng khác xử lý
        }

        long executionTime = System.currentTimeMillis() - start;
        log.info("✔ Hoàn thành: {} - Thời gian thực thi: {} ms", methodName, executionTime);

        return proceed; // Trả về kết quả nguyên bản của phương thức gốc
    }
}
```
