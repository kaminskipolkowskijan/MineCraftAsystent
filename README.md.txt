#include <iostream>

class Prostokat {

public:
	Prostokat() {}

	Prostokat(int bm, int bw) {
		bok_mniejszy = bm;
		bok_wiekszy = bw;
		std::cout << "Wywolanie konstruktora" << std::endl;
	} 

	int bok_mniejszy;
	int bok_wiekszy;

	// metody typu setter
	void ustawDlugoscBlokuMniejszego(int d) {
		bok_mniejszy = d;
	}

	void ustawDlugoscBlokuWiekszego(int d) {
		bok_wiekszy = d;
	}

	// metody typu getter
	int wyswietlDlugoscBlokuMniejszego() {
		return bok_mniejszy;
	}

	int wyswietlDlugoscBlokuWiekszego() {
		return bok_wiekszy;
	}

};


int wyswietlDlugoscBlokuMniejszegoPozaKlasaWart(Prostokat o) {
	return o.bok_mniejszy;
}
int wyswietlDlugoscBlokuMniejszegoPozaKlasaWsk(Prostokat* o) {
	return (*o).bok_mniejszy;
}
int wyswietlDlugoscBlokuMniejszegoPozaKlasaRef(Prostokat& o) {
	return o.bok_mniejszy;
}



int main() {

	Prostokat p(3, 4);
	Prostokat d;
	p.ustawDlugoscBlokuMniejszego(2);
	p.ustawDlugoscBlokuWiekszego(6);

	p.bok_mniejszy = 4;

	/*	int bm = 9;
		p.bok_mniejszy = bm;
		int bw = 8;
		p.bok_wiekszy = 8;
	//	int bw = p.bok_wiekszy; */
	//std::cout << "Bok mniejszy ma dlugosc: " << p.bok_mniejszy << std::endl;
	//std::cout << "Bok wiekszy ma dlugosc: " << p.bok_wiekszy << std::endl;
	std::cout << std::endl;
	std::cout << "Bok mniejszy ma dlugosc: " << p.wyswietlDlugoscBlokuMniejszego() << std::endl;
	std::cout << "Bok wiekszy ma dlugosc: " << p.wyswietlDlugoscBlokuWiekszego() << std::endl;
	std::cout << std::endl;
	std::cout << "Bok mniejszy ma dlugosc: " << wyswietlDlugoscBlokuMniejszegoPozaKlasaWart(p) << std::endl;
	std::cout << "Bok mniejszy ma dlugosc: " << wyswietlDlugoscBlokuMniejszegoPozaKlasaWsk(&p) << std::endl;
	std::cout << "Bok mniejszy ma dlugosc: " << wyswietlDlugoscBlokuMniejszegoPozaKlasaRef(p) << std::endl;


	std::cin.get();
}

