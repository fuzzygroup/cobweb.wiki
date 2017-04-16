This web page talks about adding duplicate content detection to the Cobweb Crawler.

# Reason to Add Duplicate Content Detection

I recently was attempting to index the site udemy.com and I discovered a bug in the udemy site which causes infinite crawl traps which Cobweb correctly follows.  The problem is:

     <link rel="next" href="https://www.udemy.com/courses/photography/mobile-photography/all-courses/?p=2" >
     
Even if there is no data for p=2, udemy.com displays a page there and generates another link rel=next tag to p=3. You thus begin crawling and fall into crawl trap where you can easily go 10000 pages "deep" and get nothing at all.

More on this is in the [associated issue](https://github.com/stewartmckee/cobweb/issues/53).

Given that these pages are all **identical** from the body tag thru the close body tag, I would propose that this type of crawl trap get defeated by duplicate content detection via a SHA1 hash calculation.
# A Simple Approach for Detecting Duplicate Content

The first question is to first prove the thesis that udemy has duplicate content between body tags.  I used this rake task to accomplis thiat:

    # bundle exec rake crawl:cobweb_duplicate --trace
    task :cobweb_duplicate => :environment do
      url1 = "https://www.udemy.com/courses/photography/mobile-photography/all-courses/?p=1001"
      # 
      # Any of the url2s yield identical content to url1 proving the thesis about the content inside the body being identical
      #
      url2 = "https://www.udemy.com/courses/photography/mobile-photography/all-courses/?p=1000"
      url2 = "https://www.udemy.com/courses/photography/black-and-white/all-courses/?p=1000"
      url2 = "https://www.udemy.com/courses/it-and-software/all-courses/?p=500"
    
      agent = Mechanize.new
    
      page1 = agent.get(url1)
      page2 = agent.get(url2)
    
      page1_inner_body = page1.body.gsub(/\r\n/,'').match(/<body[^<]+>(.+)<\/body>/i)
      page2_inner_body = page2.body.gsub(/\r\n/,'').match(/<body[^<]+>(.+)<\/body>/i)
      if page1_inner_body
        page1_inner_body = page1_inner_body[1]
      end
      if page2_inner_body
        page2_inner_body = page2_inner_body[1]
      end
    
    
      if page1.body == page2.body
        puts "Page bodies are equal"
      elsif page1_inner_body == page2_inner_body
        puts "page bodies by inner body test are the same"
      else
        puts "page bodies are not equal"
      end
    end

No matter which url2 I choose, it always seems to yield duplicate content between the body tags.

Here is the approach I propose to use for duplicate content detection:

* when the crawler starts up clear the duplicate_content redis bucket
* when a page is encountered, grab the innermost content into a variable (the text between body and /body)
* calculate a hash with an SHA1 hash function
* check a redis bucket, duplicate_content, for the existence of the hash 
* if the hash is present in the bucket then abort the crawl
* otherwise add the hash to the bucket
* crawl the page

This should result in some duplicates due to threading / race condition issues but likely very few.

# Solving this with Redis

Here's an example of using sisadd and sismember to tackle this:

2.3.1 :002 > $redis.sadd("duplicate_content", "1234")
true

2.3.1 :003 > $redis.sismember("duplicate_content", "1234")
true

2.3.1 :004 > $redis.sismember("duplicate_content", "12345")
false

# Grafting this Into Cobweb

I'm not yet sure about how to do this specifically.
