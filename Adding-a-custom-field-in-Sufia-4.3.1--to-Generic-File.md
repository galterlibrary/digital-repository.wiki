### Overview
Sufia comes equipped with a good number of fields. However sometimes we need even more. We're gonna extend the `GenericFileRdfDatastream` to add `Abstract` (http://purl.org/dc/terms/abstract) field for display and editing. For reference see [this commit](https://github.com/galterlibrary/digital-repository/commit/55294278201fecca530e656cd1366bfb06791aed) and for some tests see [this commit](https://github.com/galterlibrary/digital-repository/commit/fc190a62547562a56efd93535c0c193629512b51). Summary of tasks:

### Getting abstract into the GenericFile object
First we need to get `abstract` into the `descMetadata` datastream. First create a directory to hold your datastreams `app/models/datastreams`.  Next add a file called `dublin_core_datastream.rb` containing:
```ruby
class DublinCoreDatastream < GenericFileRdfDatastream
  property :abstract, predicate: RDF::DC.abstract do |index|
    index.type :text
    index.as :stored_searchable
  end
end
```
We inherit from `GenericFileRdfDatastream` so we retain access to all other properties defined in this datastream. `RDF::DC.abstract` specifies the object defining abstract in Dublin Core vocabulary.

If you now run `DublinCoreDatastream.new.abstract` in your rails console it should return an empty array.

Now we need to tell `GenericFile` to use the new datastream. Add the following lines somewhere at the top of `app/models/generic_file.rb`:
```ruby
has_metadata 'descMetadata', type: DublinCoreDatastream
has_attributes :abstract, datastream: 'descMetadata', multiple: true
```
Now we should have access to `abstract` attribute. To verify run `GenericFile.new.abstract` in rails console. It should once again return an empty array.

### Making it searchable with Blacklight
Edit edit `app/controllers/catalog_controller.rb` and in `configure_blacklight do |config|` add:
```ruby
config.add_index_field solr_name("desc_metadata__abstract", :stored_searchable), label: "Abstrct", itemprop: 'abstract'
config.add_show_field solr_name("desc_metadata__abstract", :stored_searchable), label: "Abstract"
config.add_search_field('abstract') do |field|
  field.label = "Abstract"
  field.solr_parameters = {
    :"spellcheck.dictionary" => "abstract"
  }
  solr_name = solr_name("desc_metadata__abstract", :stored_searchable)
  field.solr_local_parameters = {
    qf: solr_name,
    pf: solr_name
  }
end
```
### Viewing and editing
Finally we need to make the new field usable in Sufia. First copyt `config/locales/sufia.en.yml` from the Sufia gem to `config/locales` in your app director. In `en: sufia: field_label:` add `abstract:         "Abstract"`. Optionally you can add help and accessibility information.

Sufia knows what fields to display by looking for files in `app/views/records/show_fields` directory. Additionally, the templates need to be named based on attribute you're adding. In this case we create a file called `_abstract.html.erb` that contains:
```rhtml
<% Array(record.abstract).each do |abst| %>
  <span itemprop="abstract">
  <%= iconify_auto_link(abst) %>
  </span>
  <br />
<% end %>
```

You also need to edit `app/models/generic_file.rb`:
```ruby
def terms_for_display
  super + [:abstract]
end
```
This will append `:abstract` to other default fields. It is also where you can control the order in which the fields are displayed.

Now if you go to any view or edit a record, the abstract field should show up.  If you try to save a value in the abstract field however, it won't work. This is due to mass-assignment of attributes protection in sufia and you have to edit `app/models/generic_file.rb` again:
```
  attr_accessible :resource_type, :title, :creator, :contributor, :description,
    :tag, :rights, :publisher, :date_created, :subject, :language, :identifier,
    :based_near, :related_url, :abstract
```
We need to list all attributes we want to be able to mass-assign, including the default once that come with Sufia.

Enjoy.
