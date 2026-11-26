# gong-chase-comparing-limb-sharpness
Compares the limb sharpness of the GONG and CHASE (wing and core) images. 

Uses the python libraries:
import sunpy
import sunpy.map
import numpy as np
from math import *
import astropy.units as u
from astropy.io import fits
import os
from pathlib import Path
import pandas as pd
import matplotlib.image as mpimg
import matplotlib.pyplot as plt
import re
import glob

#Extra functions/modules from libraries
from astropy.coordinates import SkyCoord
from sunpy.coordinates import frames
from astropy.time import Time
from astropy.coordinates import get_sun
from astropy.constants import R_sun
from sunpy.coordinates import sun
from scipy.ndimage import map_coordinates, gaussian_filter1d
from scipy.ndimage import label
