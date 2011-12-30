These are the steps I used to add the CSW12 lexicon:

    wget http://svn.pietdepsi.com/repos/projects/zyzzyva/trunk/data/words/British/CSW12.txt (thanks Michael!)
    python makedawg.py ../words/CSW12.txt -o CSW12.trie -r CSW12_r.trie   (in my dbCreator directory)
    mv CSW12.trie ../words/
    mv CSW12_r.trie ../words/
    
added code in this commit: 
    
    ./dbCreator OWL2 CSW07 CSW12   (in my dbCreator-build-desktop directory)

    mysql -u root -p mypass
    for each of base_lexicon, base_word, base_alphagram:
        delete from base___tablename___
        load data infile '/Users/cesar/coding/webolith/dbCreator-build-desktop/{alphs,words,lex}.txt' into table base___tablename___ fields terminated by ',';
