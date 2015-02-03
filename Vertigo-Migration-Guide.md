# from 0.7.2 to 0.7.3
* NameSpace2Java : build-mda.properties file must be in classPath. (Ex: file:build-mda.properties -> /META-INF/build-mda.properties)
* managers-mda.xml : MdaManager refactored, exemple : 
```XML
<component api="MdaManager" class="io.vertigo.studio.impl.mda.MdaManagerImpl">
	<param name="projectPackageName" value="io.vertigo.dynamock" />
	<param name="targetGenDir" value="target/javagen/" />
	<param name="encoding" value="utf8" />
	<plugin class="io.vertigo.studio.plugins.mda.domain.DomainGeneratorPlugin">
		<param name="generateDtResources" value="true" />
		<param name="generateJpaAnnotations" value="true" />
		<param name="generateDtDefinitions" value="true" />
		<param name="generateDtObject" value="true" />
	</plugin>	
	<plugin class="io.vertigo.studio.plugins.mda.domain.SqlGeneratorPlugin">
		<param name="baseCible" value="PostgreSql" />
		<param name="generateDrop" value="true" />
	</plugin>	
	<plugin class="io.vertigo.studio.plugins.mda.domain.JSGeneratorPlugin">
		<param name="generateDtResourcesJS" value="true" />
		<param name="generateJsDtDefinitions" value="true" />
	</plugin>
	<plugin class="io.vertigo.studio.plugins.mda.task.TaskGeneratorPlugin" />
	<!-- plugin class="io.vertigo.studio.plugins.mda.search.SearchGeneratorPlugin"/ -->
	<plugin class="io.vertigo.studio.plugins.mda.file.FileInfoGeneratorPlugin"/>
</component>
```

* managers.xml : params in web.xml must be prefixed by ``boot.`` <br/>Exemple : ``db.source`` -> ``boot.db.source``

* persistence.xml : To fix hibernate sequence your must remove the parameter ``hibernate.id.new_generator_mappings``