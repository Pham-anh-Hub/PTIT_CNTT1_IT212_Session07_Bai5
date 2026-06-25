
#       BÀI TẬP 5

## 1. Ý đồ thiết kế quy trình giải mã và kiểm thử lỗi
 - Module SecurityDecryptor có nhiệm vụ nhận chuỗi mật khẩu DB đã mã hóa từ config string hoặc biến môi trường, sau đó giải mã bằng AES để cung cấp mật khẩu dạng rõ cho tầng kết nối cơ sở dữ liệu.
### Quy trình đề xuất:

   1. **Đọc cấu hình**

    * Ưu tiên lấy giá trị từ biến môi trường.
    * Nếu không có thì lấy từ file cấu hình.
    * Không ghi log trực tiếp mật khẩu mã hóa hoặc mật khẩu sau giải mã.

   2. **Kiểm tra đầu vào**

       * Chuỗi mã hóa không được `null`, rỗng hoặc chỉ chứa khoảng trắng.
       * Kiểm tra định dạng dữ liệu mã hóa, ví dụ Base64 hợp lệ.
       * Kiểm tra khóa AES có tồn tại và đúng độ dài.

   3. **Giải mã AES**

       * Dùng thuật toán an toàn như `AES/GCM/NoPadding`.
       * Tách các thành phần cần thiết: IV, ciphertext và authentication tag.
       * Thực hiện giải mã bằng khóa bí mật lấy từ môi trường hoặc hệ thống quản lý secret.

   4. **Trả kết quả**

       * Nếu giải mã thành công, trả về mật khẩu dạng rõ cho module kết nối DB.
       * Không lưu mật khẩu dạng rõ vào biến tĩnh, cache lâu dài hoặc log.

   5. **Xử lý lỗi**

       * Bao bọc lỗi kỹ thuật bằng exception nghiệp vụ, ví dụ `DecryptionException`.
       * Thông báo lỗi chung chung, không làm lộ khóa AES, IV, ciphertext hay mật khẩu DB.


### Kiểm thử lỗi cần thực hiện

| Trường hợp                   | Input / Điều kiện                                | Kết quả mong đợi                                                  |
| ---------------------------- | ------------------------------------------------ | ----------------------------------------------------------------- |
| Chuỗi mã hóa hợp lệ          | Ciphertext đúng, khóa đúng                       | Giải mã thành công, trả về mật khẩu gốc                           |
| Config bị `null`             | Không có config string                           | Ném `IllegalArgumentException` hoặc `DecryptionException`         |
| Config rỗng                  | `""` hoặc `"   "`                                | Báo lỗi cấu hình không hợp lệ                                     |
| Base64 không hợp lệ          | `"abc@#$%"`                                      | Ném lỗi định dạng dữ liệu mã hóa                                  |
| Khóa AES không tồn tại       | Biến môi trường key không có                     | Báo lỗi thiếu khóa giải mã                                        |
| Khóa AES sai                 | Ciphertext đúng nhưng key khác                   | Giải mã thất bại, không trả mật khẩu                              |
| IV thiếu hoặc sai độ dài     | Dữ liệu mã hóa bị cắt                            | Báo lỗi dữ liệu mã hóa không hợp lệ                               |
| Ciphertext bị thay đổi       | Sửa một ký tự trong chuỗi mã hóa                 | AES-GCM phát hiện dữ liệu bị giả mạo và ném lỗi                   |
| Sai thuật toán/chế độ mã hóa | Cấu hình dùng AES-CBC nhưng code yêu cầu AES-GCM | Báo lỗi không tương thích thuật toán                              |
| Mật khẩu sau giải mã rỗng    | Ciphertext giải mã ra chuỗi rỗng                 | Báo lỗi mật khẩu DB không hợp lệ                                  |
| Không rò rỉ thông tin        | Bất kỳ lỗi nào                                   | Log chỉ chứa mã lỗi/ngữ cảnh, không chứa password hoặc secret key |

### Nguyên tắc chính cần chú ý
* Ưu tiên AES-GCM vì có kiểm tra tính toàn vẹn dữ liệu.
  * Secret key phải nằm trong biến môi trường hoặc secret manager, không hard-code trong mã nguồn.
  * Exception trả ra ngoài chỉ nên có thông tin an toàn, ví dụ: `Cannot decrypt database credential`.
  * Unit test nên mock nguồn cấu hình/biến môi trường để kiểm tra độc lập từng nhánh lỗi.


## 2. Nội dung prompt gửi AI
#### Prompt 1:
```
Với vai trò của 1 Kiến trúc sư hệ thống và bối cảnh 
Bối cảnh: Bạn đang xây dựng một module bảo mật (SecurityDecryptor) cho ứng dụng tài chính để giải mã chuỗi mật khẩu cơ sở dữ liệu (Database Password) đã được mã hóa bằng thuật toán AES. Mật khẩu mã hóa này được truyền vào dưới dạng một chuỗi cấu hình (Config string) hoặc lấy từ biến môi trường của hệ thống.
bạn hãy đưa ra mô tả ngắn gọn cho ý đồ thiết kế quy trình giải mã và kiểm thử lỗi cho TH trên

Từ ý đồ thiết kế đó và với vai trò của 1 kỹ sư hệ thống
tạo ra lớp SecurityDecryptor với phương thức decrypt(String encryptedPassword, String secretKey) sử dụng thuật toán AES trong Java. 
Ràng buộc: phiên bản Java 17, sử dụng thư viện bảo mật mặc định javax.crypto.

Chuyện gì xảy ra nếu chuỗi mật khẩu bị rỗng, sai khóa giải mã (secretKey), hoặc key bị null? Làm thế nào để code bẫy các lỗi này (BadPaddingException, InvalidKeyException), 
ném ngoại lệ bảo mật tùy chỉnh `DecryptionException` và ghi log an toàn mà không làm rò rỉ thông tin nhạy cảm của mật khẩu gốc?
```

#### Nội dung phản hồi với vế prompt thứ 2
```
import javax.crypto.Cipher;
import javax.crypto.SecretKey;
import javax.crypto.spec.GCMParameterSpec;
import javax.crypto.spec.SecretKeySpec;
import java.nio.ByteBuffer;
import java.nio.charset.StandardCharsets;
import java.util.Base64;

public class SecurityDecryptor {

    private static final String ALGORITHM = "AES/GCM/NoPadding";
    private static final int GCM_TAG_LENGTH = 128; // bits
    private static final int IV_LENGTH = 12;       // bytes, recommended for GCM

    /**
     * Giải mã mật khẩu DB theo định dạng Base64(IV + CipherText + AuthTag).
     *
     * @param encryptedPassword Chuỗi mã hóa Base64
     * @param secretKey Khóa AES dạng Base64, độ dài sau decode phải là 16, 24 hoặc 32 bytes
     * @return Mật khẩu DB sau khi giải mã
     * @throws DecryptionException nếu dữ liệu hoặc khóa không hợp lệ / giải mã thất bại
     */
    public String decrypt(String encryptedPassword, String secretKey) {
        validateInput(encryptedPassword, "encryptedPassword");
        validateInput(secretKey, "secretKey");

        try {
            byte[] encryptedData = Base64.getDecoder().decode(encryptedPassword);
            byte[] keyBytes = Base64.getDecoder().decode(secretKey);

            validateAesKeyLength(keyBytes);

            if (encryptedData.length <= IV_LENGTH) {
                throw new DecryptionException("Encrypted password data is invalid.");
            }

            ByteBuffer buffer = ByteBuffer.wrap(encryptedData);

            byte[] iv = new byte[IV_LENGTH];
            buffer.get(iv);

            byte[] cipherTextWithTag = new byte[buffer.remaining()];
            buffer.get(cipherTextWithTag);

            SecretKey aesKey = new SecretKeySpec(keyBytes, "AES");

            Cipher cipher = Cipher.getInstance(ALGORITHM);
            GCMParameterSpec gcmSpec = new GCMParameterSpec(GCM_TAG_LENGTH, iv);

            cipher.init(Cipher.DECRYPT_MODE, aesKey, gcmSpec);

            byte[] decryptedBytes = cipher.doFinal(cipherTextWithTag);
            String decryptedPassword = new String(decryptedBytes, StandardCharsets.UTF_8);

            if (decryptedPassword.isBlank()) {
                throw new DecryptionException("Decrypted password is invalid.");
            }

            return decryptedPassword;

        } catch (IllegalArgumentException e) {
            throw new DecryptionException("Encrypted password or secret key is not valid Base64.", e);
        } catch (DecryptionException e) {
            throw e;
        } catch (Exception e) {
            // Không đưa encryptedPassword, secretKey hoặc password vào message/log
            throw new DecryptionException("Cannot decrypt database credential.", e);
        }
    }

    private void validateInput(String value, String fieldName) {
        if (value == null || value.isBlank()) {
            throw new DecryptionException(fieldName + " must not be null or blank.");
        }
    }

    private void validateAesKeyLength(byte[] keyBytes) {
        int length = keyBytes.length;

        if (length != 16 && length != 24 && length != 32) {
            throw new DecryptionException(
                    "AES key must contain 16, 24, or 32 bytes after Base64 decoding."
            );
        }
    }
}
```

```
public class DecryptionException extends RuntimeException {

    public DecryptionException(String message) {
        super(message);
    }

    public DecryptionException(String message, Throwable cause) {
        super(message, cause);
    }
}
```

Ví dụ cách gọi:
```
String encryptedPassword = System.getenv("DB_ENCRYPTED_PASSWORD");
String secretKey = System.getenv("DB_AES_SECRET_KEY");

SecurityDecryptor decryptor = new SecurityDecryptor();

try {
    String databasePassword = decryptor.decrypt(encryptedPassword, secretKey);

    // Dùng databasePassword để tạo kết nối DB.
    // Không in databasePassword ra log.
} catch (DecryptionException ex) {
    throw new IllegalStateException("Database configuration is invalid.", ex);
}
```

Định dạng đầu vào được lớp này hỗ trợ:

```
encryptedPassword = Base64(IV 12 bytes + CipherText + GCM Authentication Tag)
secretKey         = Base64(AES key 16 / 24 / 32 bytes)
```

#### Nội dung phản hồi với kịch bản What-if

Nếu không xử lý đúng, các tình huống này sẽ gây lỗi khi giải mã:

* **`encryptedPassword` rỗng/null**: không thể decode Base64 hoặc không có dữ liệu để giải mã.
* **`secretKey` null/rỗng**: không thể tạo AES key; nên chặn trước khi gọi `Cipher.init(...)`.
* **Sai `secretKey` hoặc ciphertext bị sửa**: với `AES/GCM/NoPadding`, thường phát sinh `AEADBadTagException` (là một dạng `BadPaddingException`) khi gọi `cipher.doFinal(...)`.
* **Key sai độ dài / key không hợp lệ**: có thể phát sinh `InvalidKeyException` tại `cipher.init(...)`.

Nên tách rõ các nhóm lỗi: lỗi đầu vào, lỗi khóa, và lỗi xác thực/giải mã. Không log `encryptedPassword`, `secretKey`, IV hoặc mật khẩu sau giải mã.

```
import javax.crypto.AEADBadTagException;
import javax.crypto.BadPaddingException;
import javax.crypto.Cipher;
import javax.crypto.IllegalBlockSizeException;
import javax.crypto.SecretKey;
import javax.crypto.spec.GCMParameterSpec;
import javax.crypto.spec.SecretKeySpec;
import java.nio.ByteBuffer;
import java.nio.charset.StandardCharsets;
import java.security.InvalidKeyException;
import java.security.GeneralSecurityException;
import java.util.Base64;
import java.util.logging.Level;
import java.util.logging.Logger;

public class SecurityDecryptor {

    private static final Logger LOGGER =
            Logger.getLogger(SecurityDecryptor.class.getName());

    private static final String TRANSFORMATION = "AES/GCM/NoPadding";
    private static final int GCM_TAG_LENGTH = 128;
    private static final int IV_LENGTH = 12;

    public String decrypt(String encryptedPassword, String secretKey) {
        validateNotBlank(encryptedPassword, "encryptedPassword");
        validateNotBlank(secretKey, "secretKey");

        try {
            byte[] encryptedData = Base64.getDecoder().decode(encryptedPassword);
            byte[] keyBytes = Base64.getDecoder().decode(secretKey);

            validateAesKeyLength(keyBytes);
            validateEncryptedDataLength(encryptedData);

            ByteBuffer buffer = ByteBuffer.wrap(encryptedData);

            byte[] iv = new byte[IV_LENGTH];
            buffer.get(iv);

            byte[] cipherTextWithTag = new byte[buffer.remaining()];
            buffer.get(cipherTextWithTag);

            SecretKey aesKey = new SecretKeySpec(keyBytes, "AES");

            Cipher cipher = Cipher.getInstance(TRANSFORMATION);
            GCMParameterSpec gcmSpec =
                    new GCMParameterSpec(GCM_TAG_LENGTH, iv);

            cipher.init(Cipher.DECRYPT_MODE, aesKey, gcmSpec);

            byte[] plainBytes = cipher.doFinal(cipherTextWithTag);
            String password = new String(plainBytes, StandardCharsets.UTF_8);

            if (password.isBlank()) {
                logSecurityFailure("Decrypted credential is blank", null);
                throw new DecryptionException("Decrypted credential is invalid.");
            }

            return password;

        } catch (IllegalArgumentException e) {
            // Base64 decode lỗi hoặc dữ liệu không đúng định dạng
            logSecurityFailure("Credential configuration has invalid encoding", e);
            throw new DecryptionException(
                    "Database credential configuration is invalid.", e
            );

        } catch (InvalidKeyException e) {
            // Key AES sai định dạng, sai độ dài hoặc không được hỗ trợ
            logSecurityFailure("AES key is invalid", e);
            throw new DecryptionException(
                    "Database credential cannot be decrypted.", e
            );

        } catch (AEADBadTagException | BadPaddingException e) {
            // Sai secretKey hoặc ciphertext/IV bị thay đổi
            logSecurityFailure("Credential authentication failed", e);
            throw new DecryptionException(
                    "Database credential cannot be decrypted.", e
            );

        } catch (IllegalBlockSizeException e) {
            logSecurityFailure("Encrypted credential has invalid block structure", e);
            throw new DecryptionException(
                    "Database credential cannot be decrypted.", e
            );

        } catch (GeneralSecurityException e) {
            logSecurityFailure("Unexpected cryptographic failure", e);
            throw new DecryptionException(
                    "Database credential cannot be decrypted.", e
            );
        }
    }

    private void validateNotBlank(String value, String fieldName) {
        if (value == null || value.isBlank()) {
            logSecurityFailure("Missing required security configuration: " + fieldName, null);
            throw new DecryptionException(
                    "Required security configuration is missing."
            );
        }
    }

    private void validateAesKeyLength(byte[] keyBytes) {
        int length = keyBytes.length;

        if (length != 16 && length != 24 && length != 32) {
            logSecurityFailure("AES key has unsupported length", null);
            throw new DecryptionException(
                    "Database credential cannot be decrypted."
            );
        }
    }

    private void validateEncryptedDataLength(byte[] encryptedData) {
        // IV + ít nhất authentication tag 16 bytes
        if (encryptedData.length <= IV_LENGTH + 16) {
            logSecurityFailure("Encrypted credential payload is too short", null);
            throw new DecryptionException(
                    "Database credential configuration is invalid."
            );
        }
    }

    private void logSecurityFailure(String event, Exception exception) {
        if (exception == null) {
            LOGGER.warning(() -> "Security decryptor failure: " + event);
        } else {
            // Chỉ log loại lỗi, không log ciphertext/key/password.
            LOGGER.log(
                    Level.WARNING,
                    "Security decryptor failure: {0}. Error type: {1}",
                    new Object[]{event, exception.getClass().getSimpleName()}
            );
        }
    }
}
```

```
public class DecryptionException extends RuntimeException {

    public DecryptionException(String message) {
        super(message);
    }

    public DecryptionException(String message, Throwable cause) {
        super(message, cause);
    }
}
```

Ví dụ log an toàn:

```
WARNING: Security decryptor failure: Credential authentication failed. Error type: AEADBadTagException
```

Không nên log theo kiểu sau vì sẽ làm lộ secret:

```
LOGGER.warning("Decrypt failed: " + encryptedPassword);
LOGGER.warning("Secret key: " + secretKey);
LOGGER.warning("Original password: " + password);
```





