To make Kura work with newer versions of Eclipse, modify the lifecycle mapping by adding these XML lines

```xml
<?xml version="1.0" encoding="UTF-8"?>
<lifecycleMappingMetadata>
    <lifecycleMappingFilters>
        <lifecycleMappingFilter>
            <symbolicName>org.eclipse.m2e.pde.connector</symbolicName>
            <versionRange>[2.1.2,)</versionRange>
            <packagingTypes>
                <packagingType>eclipse-test-plugin</packagingType>
                <packagingType>eclipse-plugin</packagingType>
                <packagingType>eclipse-feature</packagingType>
            </packagingTypes>
        </lifecycleMappingFilter>
    </lifecycleMappingFilters>
</lifecycleMappingMetadata>
```