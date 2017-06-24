https://docs.python.org/3/howto/pyporting.html

## Can I use python 3?

# generate a requirements.txt file

    pip freeze > requirements_generated.txt

paste the contents to 
https://caniusepython3.com/

# alternatively, install  caniusepython3
https://pypi.python.org/pypi/caniusepython3

    pip install caniusepython3
    
# run

    caniusepython3 -r requirements.txt
    caniusepython3 -p numpy scipy