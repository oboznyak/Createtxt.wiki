import java.util.*;
import java.util.stream.Collectors;

public class SubstitutionTextGenerator {
    
    // Хранилище для накопления вариантов замен
    private Map<String, List<String>> replacementVariants = new HashMap<>();
    private Map<String, List<String>> usedInsteadVariants = new HashMap<>();
    
    private static final String QUATER_SPACE = " ";
    
    /**
     * Формирует текст для "допускается замена" с учетом всех вариантов
     */
    public String replacementAllowed(String positionsStr, String itemPositionStr, 
                                     ArrayList<GSItem> replaceGroup) {
        
        // Создаем ключ для этой замены (основная позиция + группа)
        String key = "ALLOWED_" + itemPositionStr + "_" + 
                    replaceGroup.stream()
                        .map(GSItem::getPosition)
                        .collect(Collectors.joining("_"));
        
        // Форматируем текущий вариант
        String currentVariant = formatReplacementAllowed(positionsStr, itemPositionStr, replaceGroup);
        
        // Проверяем, есть ли уже варианты для этого ключа
        if (!replacementVariants.containsKey(key)) {
            replacementVariants.put(key, new ArrayList<>());
        }
        
        List<String> variants = replacementVariants.get(key);
        
        // Добавляем текущий вариант, если его еще нет
        if (!variants.contains(currentVariant)) {
            variants.add(currentVariant);
        }
        
        // Если это первый вариант - возвращаем его
        if (variants.size() == 1) {
            return currentVariant;
        } else {
            // Если уже есть варианты - объединяем через "ИЛИ"
            return combineVariantsWithOr(variants);
        }
    }
    
    /**
     * Форматирует один вариант для "допускается замена"
     */
    private String formatReplacementAllowed(String positionsStr, String itemPositionStr,
                                           ArrayList<GSItem> replaceGroup) {
        
        String positions = GroupsHelper.getPositions(positionsStr);
        String itemPos = GroupsHelper.getPositions(itemPositionStr);
        
        StringBuilder sb = new StringBuilder();
        sb.append("Допуск. замена с поз.").append(QUATER_SPACE).append(itemPos);
        
        if (replaceGroup != null && !replaceGroup.isEmpty()) {
            if (replaceGroup.size() == 1) {
                String replacePos = GroupsHelper.getPositions(
                    replaceGroup.get(0).getPosition()
                );
                sb.append(" на поз.").append(QUATER_SPACE).append(replacePos);
            } else {
                sb.append(" на поз.");
                for (int i = 0; i < replaceGroup.size(); i++) {
                    if (i == 0) {
                        String replacePos = GroupsHelper.getPositions(
                            replaceGroup.get(i).getPosition()
                        );
                        sb.append(QUATER_SPACE).append(replacePos);
                    } else {
                        sb.append(" совместно с поз.");
                        String replacePos = GroupsHelper.getPositions(
                            replaceGroup.get(i).getPosition()
                        );
                        sb.append(QUATER_SPACE).append(replacePos);
                    }
                }
            }
        }
        
        return sb.toString();
    }
    
    /**
     * Формирует текст для "применяется взамен" с учетом всех вариантов
     */
    public String usedInstead(String positionsStr, String itemPosition,
                             ArrayList<GSItem> replaceGroup) {
        
        // Создаем ключ
        String key = "INSTEAD_" + itemPosition + "_" +
                    replaceGroup.stream()
                        .map(GSItem::getPosition)
                        .collect(Collectors.joining("_"));
        
        // Форматируем текущий вариант
        String currentVariant = formatUsedInstead(positionsStr, itemPosition, replaceGroup);
        
        // Добавляем в хранилище
        if (!usedInsteadVariants.containsKey(key)) {
            usedInsteadVariants.put(key, new ArrayList<>());
        }
        
        List<String> variants = usedInsteadVariants.get(key);
        
        if (!variants.contains(currentVariant)) {
            variants.add(currentVariant);
        }
        
        // Возвращаем результат
        if (variants.size() == 1) {
            return currentVariant;
        } else {
            return combineVariantsWithOr(variants);
        }
    }
    
    /**
     * Форматирует один вариант для "применяется взамен"
     */
    private String formatUsedInstead(String positionsStr, String itemPosition,
                                    ArrayList<GSItem> replaceGroup) {
        
        String positions = GroupsHelper.getPositions(positionsStr);
        String itemPos = GroupsHelper.getPositions(itemPosition);
        
        StringBuilder sb = new StringBuilder();
        sb.append("Примен. с поз.").append(QUATER_SPACE).append(itemPos);
        sb.append(" взамен поз.");
        
        if (replaceGroup != null && !replaceGroup.isEmpty()) {
            if (replaceGroup.size() == 1) {
                String replacePos = GroupsHelper.getPositions(
                    replaceGroup.get(0).getPosition()
                );
                sb.append(QUATER_SPACE).append(replacePos);
            } else {
                for (int i = 0; i < replaceGroup.size(); i++) {
                    String replacePos = GroupsHelper.getPositions(
                        replaceGroup.get(i).getPosition()
                    );
                    
                    if (i == 0) {
                        sb.append(QUATER_SPACE).append(replacePos);
                    } else {
                        sb.append(" совместно с поз.");
                        sb.append(QUATER_SPACE).append(replacePos);
                    }
                }
            }
        }
        
        return sb.toString();
    }
    
    /**
     * Объединяет варианты через "ИЛИ"
     */
    private String combineVariantsWithOr(List<String> variants) {
        if (variants.size() == 1) {
            return variants.get(0);
        }
        
        StringBuilder sb = new StringBuilder();
        for (int i = 0; i < variants.size(); i++) {
            if (i > 0) {
                sb.append(" или ");
            }
            
            // Извлекаем только часть после "на поз." для компактности
            String variant = variants.get(i);
            int idx = variant.indexOf(" на поз.");
            if (idx != -1) {
                sb.append(variant.substring(idx + 1));
            } else {
                sb.append(variant);
            }
        }
        
        // Добавляем начало из первого варианта
        String firstVariant = variants.get(0);
        int firstIdx = firstVariant.indexOf(" на поз.");
        if (firstIdx != -1) {
            return firstVariant.substring(0, firstIdx + 1) + sb.toString();
        }
        
        return sb.toString();
    }
}

// Вспомогательные классы (как в вашем коде)
class GroupsHelper {
    public static String getPositions(String positionsStr) {
        // Ваша реализация преобразования позиций
        return positionsStr.replace("-", ", ");
    }
    
    public static String getItemsPosition(ArrayList<GSItem> group) {
        return group.stream()
            .map(GSItem::getPosition)
            .collect(Collectors.joining("-"));
    }
}

class GSItem {
    private String position;
    
    public String getPosition() {
        return position;
    }
    
    public void setPosition(String position) {
        this.position = position;
    }
}