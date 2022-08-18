# eMDE
eMDE is a component with a top-level metamodel which enables to support metamodel extensions by aggregation. This component is essentially used for viewpoint development.
## Public interface
### DETAILED API
The eMDE API has an EMF-based API deduced from the following metamodel.
 
![The eMDE metamodel](https://user-images.githubusercontent.com/34767327/185392161-61ed5de6-0737-42b6-865b-154d8efe3f8d.png)

eMDE is a reduced component but structuring for depending components. Indeed, for introduction of the “extension by aggregation” capability, the extensible metaclasses have to inherit from the ExtensibleElement metaclass. Then, when the eMDE metamodel evolves, impacts must be measured for all the metamodels depending on eMDE.

### Extensibility
eMDE offers an extension mechanism and the metamodel can be considered itself as an extension point. Aggregating metaclasses inherit from the ElementExtension metaclass. From the extended metaclasses (i.e., ExtensibleElement metaclasses) side, aggregated values are accessible via the “ownedExtensions” reference.

