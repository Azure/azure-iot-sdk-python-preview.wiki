Currently we have a way to create the entire X-509 chain using a [python script](https://github.com/Azure/azure-iot-sdk-python-preview/blob/master/scripts/create_x509_chain.py) kept in the scripts folder. These certificates can be used in the X-509 samples we have in our samples directory. 

This script will create a basic X-509 chain consisting of root chain which is a CA, an intermediate certificate that is related to the root and also a CA and  and a leaf/device certificate that is related to the intermediate and a non CA .

## Usage for producing certificate chain

There are some arguments that need to be passed while calling the script in order to create the full fledged chain :- 
1. common portion of mandatory common name
   - The common name is used as a common portion for common names for all the certs. This common name is appended to the words `root`, `inter` and `device` to create 3 separate common names for the 3 certificates. 
2. password for ca certificate
   - Used to create the private key of the root certificate.
3. password for intermediate certificate
   - Used to create the private key of the intermediate certificate.
4. password for device or leaf certificate
   - Used to create the private key of the leaf/device certificate.

#### Example usage

```
python create_x509_chain.py "leviosa" --ca-password "hogwarts" --intermediate-password "hogwartsi" --device-password "hogwartsd"
```

## Usage for producing verification cert for the ca cert that was uploaded to IoT Hub

Depending on what sample we are trying to run the root certificate may need to be uploaded to the certificate section of the IoT Hub. And after uploading this certificate a verification code needs to be generated. This verification code needs to be further used to generate a verification certificate. This verification certificate needs to be uploaded to prove that we actually possess the certificate. More detailed steps can be found [here](https://docs.microsoft.com/en-us/azure/iot-dps/how-to-verify-certificates).

#### Example usage
```
python create_x509_chain.py "leviosa" --ca-password "hogwarts" --mode verification --nonce 5D153F73D0B6054A26DE56B3CA7398D459802706C4B05883
```

## Pointers for samples

To make the samples or real code work there are certain conventions that need to be kept in mind.
* The common name of a certificate can not have any spaces within them.
* For provisioning purposes, the __common name__ of the device certificate needs to be exactly equal to the __registration id__ of the individual enrollment.
* For any IoT Hub cases the root certificate must be uploaded to the `certificates` section on the IoT Hub and a proof of possession must be done.
  * For IoT Hub purposes while sending telemetry from device, the __device id__ needs to exactly equal to the __common name__ of the device/leaf certificate. For example if my `device_id` is `accio` then the common name of the leaf/device certificate needs to be `accio` as well.
  * For IoT Hub purposes while sending telemetry from module, the __common name__ of the device certificate needs to be exactly equal to `<device_id>/<module_id>`. For example if my device_id is `expecto` and my module_id is `patronum` then the common name of the leaf/device certificate should be `expecto/patronum`
* For checking whether certificates are valid as well as checking what common names they have created with the [certlogic-decoder](https://certlogik.com/decoder/) may be used.
