# Test Case 01: Düzgün olmayan Bearer Token ilə giriş yoxlanışı

**Testin məqsədi:** Sistemə etibarsız və ya korlanmış token ilə daxil olmağa çalışarkən sistemin 401 xətası verib-vermədiyini yoxlamaq.

---

### Məlumatlar

*   **Title:** Düzgün olmayan Bearer Token ilə sistemə daxilolma cəhdi
*   **Precondition:** 
    *   İstifadəçinin əlində etibarsız/korlanmış Bearer Token var.
    *   API/Saytın login funksionallığı aktivdir.

### Addımlar (Steps)

1.  Sayta və ya müvafiq API endpoint-inə daxil olun.
2.  Header hissəsində `Authorization: Bearer <invalid_token>` parametrini daxil edin.
3.  Sorğunu icra edin (Send request).

### Nəticələr

*   **Expected Result (Gözlənilən nəticə):** Sistem etibarsız tokeni qəbul etməməli və istifadəçiyə `401 Unauthorized` status kodu ilə xəta qaytarmalıdır.
*   **Actual Result (Real nəticə):** 401 xətası alındı.
*   **Status:** ✅ Passed

### Environment
*   **URL:** [Bura test etdiyiniz linki yazın]
*   **Tool:** Postman / Swagger / Chrome DevTools
*   **Date:** 22.06.2026
