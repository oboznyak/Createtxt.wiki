import java.io.*;
import java.net.HttpURLConnection;
import java.net.URL;
import java.net.URLEncoder;
import java.nio.charset.StandardCharsets;
import java.util.regex.Matcher;
import java.util.regex.Pattern;

public class HttpURLConnectionExample {
    
    public static void main(String[] args) {
        try {
            // GET запрос - получить страницу
            String htmlContent = sendGetRequest("https://example.com/form");
            System.out.println("Получена страница:\n" + htmlContent);
            
            // Найти форму и её параметры
            String actionUrl = extractFormAction(htmlContent);
            Map<String, String> formData = extractFormFields(htmlContent);
            
            // Заполнить данные формы
            formData.put("username", "testuser");
            formData.put("password", "testpass");
            
            // POST запрос - отправить форму (эмуляция нажатия кнопки)
            String response = sendPostRequest(actionUrl, formData);
            System.out.println("Ответ после отправки формы:\n" + response);
            
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
    
    // GET запрос
    public static String sendGetRequest(String urlString) throws IOException {
        URL url = new URL(urlString);
        HttpURLConnection connection = (HttpURLConnection) url.openConnection();
        connection.setRequestMethod("GET");
        connection.setRequestProperty("User-Agent", "Mozilla/5.0");
        
        StringBuilder response = new StringBuilder();
        try (BufferedReader reader = new BufferedReader(
                new InputStreamReader(connection.getInputStream()))) {
            String line;
            while ((line = reader.readLine()) != null) {
                response.append(line);
            }
        }
        
        connection.disconnect();
        return response.toString();
    }
    
    // POST запрос (эмуляция отправки формы)
    public static String sendPostRequest(String urlString, Map<String, String> formData) 
            throws IOException {
        URL url = new URL(urlString);
        HttpURLConnection connection = (HttpURLConnection) url.openConnection();
        
        connection.setRequestMethod("POST");
        connection.setRequestProperty("Content-Type", "application/x-www-form-urlencoded");
        connection.setRequestProperty("User-Agent", "Mozilla/5.0");
        connection.setDoOutput(true);
        
        // Подготовка данных формы
        String postData = buildFormDataString(formData);
        
        // Отправка данных
        try (OutputStream os = connection.getOutputStream()) {
            byte[] input = postData.getBytes(StandardCharsets.UTF_8);
            os.write(input, 0, input.length);
        }
        
        // Чтение ответа
        StringBuilder response = new StringBuilder();
        try (BufferedReader reader = new BufferedReader(
                new InputStreamReader(connection.getInputStream()))) {
            String line;
            while ((line = reader.readLine()) != null) {
                response.append(line);
            }
        }
        
        connection.disconnect();
        return response.toString();
    }
    
    // Построение строки данных формы
    private static String buildFormDataString(Map<String, String> formData) {
        StringBuilder result = new StringBuilder();
        for (Map.Entry<String, String> entry : formData.entrySet()) {
            if (result.length() > 0) result.append("&");
            result.append(URLEncoder.encode(entry.getKey(), StandardCharsets.UTF_8));
            result.append("=");
            result.append(URLEncoder.encode(entry.getValue(), StandardCharsets.UTF_8));
        }
        return result.toString();
    }
    
    // Извлечение action атрибута формы
    private static String extractFormAction(String html) {
        Pattern pattern = Pattern.compile("<form[^>]*action=\"([^\"]*)\"[^>]*>", Pattern.CASE_INSENSITIVE);
        Matcher matcher = pattern.matcher(html);
        if (matcher.find()) {
            return matcher.group(1);
        }
        return ""; // Если action не указан, форма отправляется на текущий URL
    }
    
    // Извлечение полей формы
    private static Map<String, String> extractFormFields(String html) {
        Map<String, String> fields = new HashMap<>();
        
        // Поиск input полей
        Pattern inputPattern = Pattern.compile(
            "<input[^>]*name=\"([^\"]*)\"[^>]*value=\"([^\"]*)\"[^>]*>", 
            Pattern.CASE_INSENSITIVE
        );
        Matcher inputMatcher = inputPattern.matcher(html);
        
        while (inputMatcher.find()) {
            fields.put(inputMatcher.group(1), inputMatcher.group(2));
        }
        
        return fields;
    }
}