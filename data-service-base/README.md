# Data Service Base

[![Keep a Changelog v1.1.0 badge](https://img.shields.io/badge/changelog-Keep%20a%20Changelog%20v1.1.0-%23E05735)](https://github.com/fugerit-org/fj-service-helper-bom/blob/main/data-service-base/CHANGELOG.md) 

Simple data resources load/save interface layer.

Interface with just two primitive methods

- *InputStream load( String id )* for loading data
- *String save( InputStream data )* for storing data

Some implementations are 

- [FILE](https://github.com/fugerit-org/fj-service-helper-bom/blob/main/data-service-base/src/main/java/org/fugerit/java/dsb/file/FileDataServiceUUID.java)
- [RBDMS Table](https://github.com/caffetteria/data-service-db-simple)
- [CMIS](https://github.com/caffetteria/data-service-opencmis)
- [S3](https://github.com/caffetteria/data-service-s3-ecs)
- [JVFS](https://github.com/fugerit-org/fj-service-helper-bom/tree/main/data-service-jvfs#readme)

```java
package org.fugerit.java.dsb;

import java.io.IOException;
import java.io.InputStream;

/**
 * <p>Basic interface for saving/loading data.</p>
 */
public interface DataService {

	/**
	 * <p>Retrieve saved data based on ID.</p>
	 * 
	 * @param id	the id of the data to be loaded
	 * @return		the data (null if the ID does not exists)
	 * @throws IOException	if any I/O issue arises
	 */
	InputStream load( String id ) throws IOException;
	
	/**
	 * <p>Save data and assign an ID to it.</p>
	 * 
	 * @param data				the data to be saved
	 * @return					the ID assigned to saved data
	 * @throws IOException	if any I/O issue arises
	 */
	String save( InputStream data ) throws IOException;

	/**
	 * <p>Save data and assign an ID to it.</p>
	 *
	 * <p>Default implementation of this method will invoke <code>this.save( data )</code></p>
	 *
	 * @param data				the data to be saved
	 * @param resourceName		resource name to be saved
	 * @return					the ID assigned to saved data
	 * @throws IOException	if any I/O issue arises
	 */
	default String save( InputStream data, String resourceName ) throws IOException {
		return this.save( data );
	}
	
}

```