swf upload have error , becuse of :

buffer = require('zlib').inflate(buffer.slice(8, 100)); 

==>

buffer = require('zlib').inflateSync(buffer.slice(8, buffer.length));

// this ok!!!!