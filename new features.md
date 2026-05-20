Here are practical Apex code examples for each of the new features we discussed. I have kept them concise and focused on the core mechanics so you can easily adapt them to your own org.

## 1. Syntax and Business Logic Enhancements

### Null Coalescing Operator (`??`)

This operator replaces bulky ternary statements or `if/else` blocks when assigning default values.

```apex
Account acc = [SELECT Name, AnnualRevenue FROM Account LIMIT 1];

// Old way (Ternary)
Decimal revenueOld = (acc.AnnualRevenue != null) ? acc.AnnualRevenue : 0.0;

// New way (Null Coalescing Operator)
Decimal revenueNew = acc.AnnualRevenue ?? 0.0;
String accountName = acc.Name ?? 'Unknown Account';

System.debug(revenueNew);

```

### ZIP File Compression and Extraction

The `Compression` namespace allows you to handle ZIP files natively without external libraries.

```apex
// 1. COMPRESSING FILES
Compression.ZipWriter writer = new Compression.ZipWriter();

// Add files to the archive
writer.addEntry('readme.txt', Blob.valueOf('This is a text file.'));
writer.addEntry('data.json', Blob.valueOf('{"status": "active"}'));

// Generate the final ZIP Blob (can be saved as a ContentVersion)
Blob zipArchive = writer.getArchive();

// 2. EXTRACTING FILES
Compression.ZipReader reader = new Compression.ZipReader(zipArchive);

for (Compression.ZipEntry entry : reader.getEntries()) {
    System.debug('File Name: ' + entry.getName());
    Blob extractedData = reader.extract(entry);
    System.debug('Content: ' + extractedData.toString());
}

```

### Dynamic Formula Evaluation (`FormulaEval`)

This allows you to evaluate Salesforce formulas directly in Apex at runtime, which is perfect for dynamic rules engines or complex custom validation.

```apex
Account targetAccount = new Account(Name = 'Global Media', AnnualRevenue = 150000);

// Build the formula instance dynamically
FormulaEval.FormulaInstance formula = FormulaEval.FormulaBuilder.builder()
    .withReturnType(FormulaEval.FormulaReturnType.STRING)
    .withType(Account.SObjectType)
    .withFormula('IF(AnnualRevenue > 100000, "Enterprise", "SMB")')
    .build();

// Evaluate it against the record
String tierResult = (String) formula.evaluate(targetAccount);

System.debug('Account Tier: ' + tierResult); // Outputs: Enterprise

```

### Custom Iterables in `for` Loops

You can now pass a custom class that implements `Iterable<T>` directly into a standard `for` loop.

```apex
// Assuming you have a class CustomRecordList that implements Iterable<Account>
CustomRecordList myCustomList = new CustomRecordList();

// You can now iterate over it directly, natively:
for (Account acc : myCustomList) {
    System.debug(acc.Name);
}

```

---

## 2. Error Handling

### Exception Chaining (Chained Cause)

You can now pass the original exception as the second argument when throwing a custom exception. This preserves the original stack trace for debugging.

```apex
public class CustomOrderException extends Exception {}

public void processOrder() {
    try {
        // Simulating a system error (e.g., division by zero)
        Integer calculation = 1 / 0; 
    } catch (Exception originalException) {
        // Throw a custom business error, but CHAIN the original system error
        throw new CustomOrderException('Failed to process the order calculation.', originalException);
    }
}

```

> **Key insight:** When you view the logs, you will see both the `CustomOrderException` and the underlying `MathException`, making root-cause analysis much faster.

---

## 3. Native AI Integration

### Models API (`aiplatform.ModelsAPI`)

Invoke configured LLMs (Large Language Models) directly from your Apex code to generate text, summarize, or extract data.

```apex
// 1. Prepare the generation request
aiplatform.ModelsAPI.createChatGenerativeRequest request = new aiplatform.ModelsAPI.createChatGenerativeRequest();
request.prompt = 'Summarize this customer review in one short sentence: "The shoes are incredibly comfortable but the delivery took three weeks, which was frustrating."';

// 2. Specify the AI Model configured in your org (e.g., OpenAI or Anthropic)
String aiModelName = 'sfdc_ai__DefaultOpenAIGPT4'; 

try {
    // 3. Make the callout
    aiplatform.ModelsAPI_chatGenerativeResponse response = aiplatform.ModelsAPI.createChatGenerative(aiModelName, request);
    
    // 4. Retrieve the AI's response
    String aiSummary = response.generation.generatedText;
    System.debug('AI Summary: ' + aiSummary); 
    // Example Output: "The customer praised the comfort of the shoes but was frustrated by the slow delivery."
    
} catch(Exception ex) {
    System.debug('Error calling AI: ' + ex.getMessage());
}

```
