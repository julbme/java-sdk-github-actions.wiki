# Contents

1. Static imports

In order to use this SDK effectively, we recommend to statically import the following methods from the SDK:

`me.julb.sdk.github.actions.utility.GitHubActionsUtility.*`

2. Usage examples

```java
import static me.julb.sdk.github.actions.utility.GitHubActionsUtility.*;

public class HelloWorld {
	public static void main(String[] args) {
		var name = getRequiredInput("name");
		
		setOutput("message", String.format("Hello, %s", name));
	}
}
```