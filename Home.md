Welcome to the NeTEx-XML wiki!

# Versions

There is a separate set of subdirectories for each release
 
	\GitHub\NeTEx\schema\1.01\...     Jan 2015 Minor correctiosn to WSDL
	
	\GitHub\NeTEx\schema\1.00\...    August 2014  Version 1
	
	\GitHub\NeTEx\schema\0.99.8\...   May 2014 Last Published prerelase

# Directory Structure
For each release  the top level directory contains 

	\schema\1.00\ReadMe.txt          [LIST of changes]
	\schema\1.00\netex-v01.00.spp    [ XML SPY PROJECT]
	\schema\1.00\netex-v01.00.xpr    [ Oxygen Proect PROJECT]
	
	\schema\1.00\xsd                [XML schemas]

		\schema\1.00\xsd\NeTEx_publication.xsd   [XML Top level schema]
		\schema\1.00\xsd\NeTEx_publication_timetable.xsd    [XML Top level schema, timetable only]
		\schema\1.00\xsd\NeTEx_siri.xsd       [XML Top level schema with bound SIRI protocol messages]
		\schema\1.00\xsd\NeTEx_siri_SG.xsd    [XML Top level schema with bound SIRI protocol messages]
		\schema\1.00\xsd\NX.xsd               [Convenience scjema for inspecting elements

                [Subschemas]  [The XML schema body is broekn down into modular packages - see NeTEX specification]
		\schema\1.00\xsd\gml\...
		\schema\1.00\xsd\netex_framework\...
		\schema\1.00\xsd\netex_part_1\...
		\schema\1.00\xsd\netex_part_2\...
		\schema\1.00\xsd\netex_part_3\...
		\schema\1.00\xsd\netex_service\...
		\schema\1.00\xsd\siri\...
		\schema\1.00\xsd\siri_utility\...
		\schema\1.00\xsd\wsdl\...
		\schema\1.00\xsd\wsdl_model\...
		\schema\1.00\xsd\ynotation\...
	\schema\1.00\examples\... [Example  xml documents]
	\schema\1.00\tapexamples\...  [Exampl TAP TSI documents]
	
	\schema\1.00\NeTExXml-v1.00.zip     [Zip of all XSD and examples]