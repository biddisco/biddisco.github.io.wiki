```
wget https://dl.google.com/dl/cloudsdk/channels/rapid/downloads/google-cloud-sdk-221.0.0-linux-x86_64.tar.gz
tar -xzf google-cloud-sdk-221.0.0-linux-x86_64.tar.gz 
git clone https://github.com/googleapis/google-cloud-python.git
cd google-cloud-sdk
./install.sh 

gcloud auth login
gcloud projects create xxx-test-1
gcloud config set project xxx-test-1
gcloud beta emulators datastore start
```