
Phương án B là lựa chọn tối ưu nhất vì đáp ứng đầy đủ bốn cấu phần của một prompt kỹ thuật chất lượng gồm Input, Processing, Output và Language. Prompt này mô tả rõ dữ liệu đầu vào là chuỗi XML chứa các trường <id>, <amount> và <status>, xác định chính xác đầu ra là List<TransactionDTO>, đồng thời quy định chi tiết các bước xử lý như phân tích cú pháp XML, kiểm tra điều kiện biên (amount > 0, id không được rỗng), ném InvalidTransactionException khi dữ liệu không hợp lệ và xử lý các lỗi phân tích XML. Ngoài ra, phương án B còn áp dụng kỹ thuật Dry-run Chain of Thought (CoT) khi yêu cầu AI trình bày thuật toán bằng pseudocode, chạy thử với trường hợp XML lỗi trước khi sinh mã nguồn hoàn chỉnh. Điều này giúp AI suy luận có hệ thống, giảm nguy cơ bỏ sót các trường hợp ngoại lệ và tạo ra mã nguồn chính xác hơn. Ngược lại, phương án A quá ngắn gọn, không mô tả rõ cấu trúc dữ liệu, điều kiện kiểm tra hay cách xử lý lỗi nên dễ khiến AI hiểu sai yêu cầu. Phương án C lại bổ sung nhiều công nghệ và yêu cầu không liên quan như Parallel Stream, Spring XML Reader và lưu trực tiếp vào cơ sở dữ liệu, đồng thời còn yêu cầu bỏ qua các bản ghi lỗi thay vì ném ngoại lệ, trái với yêu cầu nghiệp vụ của đề bài. Vì vậy, phương án B là lựa chọn phù hợp và hiệu quả nhất.

Mã code hoàn chỉnh:
import org.w3c.dom.*;
import org.xml.sax.InputSource;
import org.xml.sax.SAXException;

import javax.xml.parsers.DocumentBuilder;
import javax.xml.parsers.DocumentBuilderFactory;
import javax.xml.parsers.ParserConfigurationException;
import java.io.StringReader;
import java.util.ArrayList;
import java.util.List;

public class TransactionXmlParser {

    public record TransactionDTO(
            String id,
            double amount,
            String status
    ) {
    }

    public static class InvalidTransactionException extends Exception {
        public InvalidTransactionException(String message) {
            super(message);
        }

        public InvalidTransactionException(String message, Throwable cause) {
            super(message, cause);
        }
    }

    public static List<TransactionDTO> parseTransactions(String xml)
            throws InvalidTransactionException {

        List<TransactionDTO> transactions = new ArrayList<>();

        try {
            DocumentBuilderFactory factory =
                    DocumentBuilderFactory.newInstance();

            factory.setFeature(
                    "http://apache.org/xml/features/disallow-doctype-decl",
                    true
            );

            DocumentBuilder builder =
                    factory.newDocumentBuilder();

            Document document = builder.parse(
                    new InputSource(new StringReader(xml))
            );

            NodeList transactionNodes =
                    document.getElementsByTagName("transaction");

            for (int i = 0; i < transactionNodes.getLength(); i++) {

                Element transaction =
                        (Element) transactionNodes.item(i);

                String id = getTagValue(transaction, "id");
                String amountText = getTagValue(transaction, "amount");
                String status = getTagValue(transaction, "status");

                if (id == null || id.trim().isEmpty()) {
                    throw new InvalidTransactionException(
                            "Transaction id cannot be null or empty."
                    );
                }

                double amount;

                try {
                    amount = Double.parseDouble(amountText);
                } catch (NumberFormatException e) {
                    throw new InvalidTransactionException(
                            "Invalid amount format: " + amountText
                    );
                }

                if (amount <= 0) {
                    throw new InvalidTransactionException(
                            "Amount must be greater than 0. Found: "
                                    + amount
                    );
                }

                transactions.add(
                        new TransactionDTO(
                                id.trim(),
                                amount,
                                status
                        )
                );
            }

            return transactions;

        } catch (ParserConfigurationException | SAXException e) {

            throw new InvalidTransactionException(
                    "Invalid XML format.",
                    e
            );

        } catch (Exception e) {

            if (e instanceof InvalidTransactionException) {
                throw (InvalidTransactionException) e;
            }

            throw new InvalidTransactionException(
                    "Unexpected error while parsing XML.",
                    e
            );
        }
    }

    private static String getTagValue(
            Element element,
            String tagName
    ) {
        NodeList nodes = element.getElementsByTagName(tagName);

        if (nodes.getLength() == 0) {
            return null;
        }

        return nodes.item(0).getTextContent();
    }

    public static void main(String[] args) {

        String xml = """
            <transactions>
                <transaction>
                    <id>TX001</id>
                    <amount>100.5</amount>
                    <status>SUCCESS</status>
                </transaction>
                <transaction>
                    <id>TX002</id>
                    <amount>250</amount>
                    <status>PENDING</status>
                </transaction>
            </transactions>
            """;

        try {
            List<TransactionDTO> list =
                    parseTransactions(xml);

            list.forEach(System.out::println);

        } catch (InvalidTransactionException e) {
            System.err.println(e.getMessage());
        }
    }
}