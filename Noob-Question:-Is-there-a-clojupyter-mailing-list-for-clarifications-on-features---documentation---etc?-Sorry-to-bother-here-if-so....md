Apologies in advance if there is a better place for this question.  
If so, please direct me there.  
My question is:

I am a new jupyter / clojupyter user, and I'd like to be able to USE results / values returned from program execution in markdown cells. Is there a way to bind references IN A MARKDOWN CELL so that I can format using MD, but use values from clojure execution?

Thanks - Sam

Greetings Sam,
I think you'd be better served to open an issue for your question.
That being said, you can use `clojupyter.display/markdown` to display markdown formatted strings in output.