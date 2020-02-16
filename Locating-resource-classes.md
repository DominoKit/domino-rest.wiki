## Locating resource classes

JAX-RS resource classes can be located by the domino-rest for client generation using one of the following approaches :

- If you have direct access to the resource class source, you can annotate the Resource interface with `@RequestFactory`.

- You can extend the resource interface and annotate the new interface with `@RequestFactory`

- Use the `@ResourceList` on a `package-info` class and specify the JAX-RS resource interfaces
```java
@ResourceList({UserResource.class, MoviesResource.IntX.class})
package com.foo.bar;

import org.dominokit.domino.rest.shared.request.service.annotations.ResourceList;
```

in this case the clients will be generated under the annotated package.