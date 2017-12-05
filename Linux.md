rsync -P -r -e 'ssh -i ~/.ssh/yz3206-key' ~/Desktop/data6998/mandarin/ yz3206@35.227.127.91:~/mandarin

rsync -P (partial) -r (recursively) -e 'ssh -i ~/.ssh/yz3206-key' ~/Desktop/data6998/mandarin/ yz3206@35.227.127.91:~/mandarin

du -sh mandarin/