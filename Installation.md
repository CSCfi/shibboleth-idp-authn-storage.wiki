    git clone https://github.com/CSCfi/shibboleth-idp-authn-storage
    cd shibboleth-idp-authn-storage
    mvn package
    cp idp-authn-impl-storage/target/idp-authn-impl-storage-0.5.0-SNAPSHOT.jar /opt/shibboleth-idp/edit-webapp/WEB-INF/lib/.
    cp idp-authn-api-storage/target/idp-authn-api-storage-0.5.0-SNAPSHOT.jar /opt/shibboleth-idp/edit-webapp/WEB-INF/lib/.
    cp -r idp-authn-impl-storage/src/main/resources/* /opt/shibboleth-idp/.
    cd /opt/shibboleth-idp/bin/
    ./build.sh 