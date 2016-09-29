```ruby
out_file = File.open('/home/deploy/thumbnail.jpg')
gf = GenericFile.find('gf_id')
gf.add_file(out_file.read, path: :thumbnail, mime_type: 'image/jpeg')
gf.save
```