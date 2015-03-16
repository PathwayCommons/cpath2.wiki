# Merger #

This module is responsible for importing and integrating.  We assume data to be imported is the most recent, has been cleaned, converted as needed, and has been persisted by hibernate.  In addition, we assume that protein and small molecule data has been previously downloaded, converted and stored in the warehouse as Entity References.  These Entity References have also been enriched with refseq, gene id, and secondary uniprot accession numbers.

```

#
# all protein rdf id's in uniprot files will follow miriam url -> urn:miriam:uniprot:P621158
# note: this is perhaps about protein reference's rdf id
# note: urn:miriam:uniprot:P621158 may better suit the corresponding unification xref, and the protein reference's can be simply "P621158" (i.e., "http://www.pathwaycommons.org#P621158").


	public void merge() {

		// create pc model
		Model pcModel= BioPAXLevel.L3.getDefaultFactory().createModel();

		// iterate over all providers
		for (Metadata metadata : metadataDAO.getAll()) {

			// get the persisted model for this provider
			Model pathwayModel = getModel(metadata);

			// iterate over all elements in pathway model
			for (BioPAXElement bpe : pathwayModel.getObjects()) {

				// check if element already exists in pc
				boolean elementExistsInPC = (pcModel.getByID(bpe.getRDFId()) != null);

				// merge all protein/SM references & controlled vocabularies
				if ((bpe instanceof ProteinReference ||
					 bpe instanceof SmallMoleculeReference ||
					 bpe instanceof ControlledVocabulary)
					&& !elementExistsInPC) {
					pcModel.add(getUtilityClass(bpe));
				}
			}

			// merge
			simpleMerger.merge(pcModel, pathwayModel);
		}

		// persist pc - placed in separate
		// method so this method is non-transactional
		// (which detaches pathwayModel from session)
		importModel(pcModel);
	}
```

SimpleMerger.merge() is a routine that exists within Paxtools:

```

	/**
	 * Merges the <em>source</em> model into <em>target</em> model.
	 *
	 * @param target model into which merging process will be done
	 * @param source model that is going to be merged with <em>target</em>
	 */
	public void merge
			(Model target, Model source)
	{

		Set<BioPAXElement> sourceElements = source.getObjects();
		for (BioPAXElement bpe : sourceElements)
		{
			BioPAXElement paxElement = target.getByID(bpe.getRDFId());
			if (paxElement == null)
			{
				target.add(bpe);
			}

		}

		for (BioPAXElement bpe : sourceElements)
		{
			updateObjectFields(bpe, target);
		}
	}

	/**
	 * Updates each value of <em>existing</em> element, using the value(s) of <em>update</em>.
	 *
	 * @param update BioPAX element of which values are ued for update
	 */
	private void updateObjectFields(BioPAXElement update, Model target)
	{
		Set<PropertyEditor> editors =
				map.getEditorsOf(update);
		for (PropertyEditor editor : editors)
		{
			if (editor instanceof ObjectPropertyEditor)
			{
				if(editor.isMultipleCardinality())
				{
					Set<BioPAXElement> values = (Set<BioPAXElement>) editor.getValueFromBean(update);
					for (BioPAXElement value : values)
					{
						migrateToPC(update, target, editor, value);
					}
				}
				else
				{
				BioPAXElement value = (BioPAXElement) editor.getValueFromBean(update);
					migrateToPC(update, target, editor, value);
				}
			}
		}

	}

	private void migrateToPC(BioPAXElement update, Model target, PropertyEditor editor,
	                         BioPAXElement value)
	{
		if (!target.contains(value))
		{
			BioPAXElement newValue = target.getByID(value.getRDFId());
			editor.setPropertyToBean(update, newValue);
		}
	}

```
