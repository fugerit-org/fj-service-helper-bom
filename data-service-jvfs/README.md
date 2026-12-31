# Data Service JVFS

[![Keep a Changelog v1.1.0 badge](https://img.shields.io/badge/changelog-Keep%20a%20Changelog%20v1.1.0-%23E05735)](https://github.com/fugerit-org/fj-service-helper-bom/blob/main/data-service-jvfs/CHANGELOG.md) 

JVFS implementation for data resources load/save interface layer.

JVFS is just a virtual file system mapping system.

```java
		JVFSDataService service = new JVFSDataService();
		service.setStoreJFolder(STORE_FOLDER);
		log.info( "data service : {}", service );
		try ( InputStream data = this.newData() ) {
			String id = DataServiceIO.saveBase64( service , TEST_DATA_BASE64 );
			String base64 = DataServiceIO.loadBase64( service , id );
			Assertions.assertEquals( TEST_DATA_BASE64 , base64 );
		}
```